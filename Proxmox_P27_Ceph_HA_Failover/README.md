# Proxmox VE 9 – P27 · Ceph High Availability and Failover Test

Créer un stockage partagé **Ceph RBD** sur trois nœuds Proxmox VE 9, puis vérifier qu’une VM HA redémarre après la perte d’un nœud.

| Nœud    | IP d’exemple    | Services Ceph du lab |
| ------- | --------------- | -------------------- |
| `pve01` | `192.168.10.15` | MON, MGR, OSD        |
| `pve02` | `192.168.10.16` | MON, MGR, OSD        |
| `pve03` | `192.168.10.17` | MON, MGR, OSD        |

Prévoir un disque de données vierge distinct du disque système par nœud, un réseau stable et assez de RAM et de CPU pour redémarrer la VM sur un survivant. Un lab imbriqué permet de simuler la perte d’un nœud virtuel. Une panne du PC physique arrête tous les nœuds de ce lab.

## 1. Vérifier le cluster Proxmox

Reprendre le P12 avec trois nœuds votants. Si le cluster à deux nœuds du P13 utilise un QDevice, le retirer pendant que les deux nœuds sont en ligne avant de joindre le troisième. Le scénario ci-dessous suppose trois nœuds et trois votes.

Sur **Node -> Shell**, vérifier le cluster.

```bash
pvecm status
pvecm nodes
```

Attendre **Quorate: Yes** et vérifier la présence des trois nœuds.

## 2. Installer Ceph et créer les OSD

1. Sur `pve01`, ouvrir **Node -> Ceph -> Install Ceph**. Choisir la version proposée et le dépôt adapté à l’abonnement. Initialiser Ceph une seule fois. Dans ce lab, sélectionner le réseau **Public Network** joignable par les trois nœuds, par exemple `192.168.10.0/24`. Un réseau de réplication dédié peut être configuré si le lab en dispose.
2. Sur `pve02` et `pve03`, installer la **même version Ceph** depuis **Node -> Ceph**. Utiliser l’initialisation existante du cluster.
3. Dans **Node -> Ceph -> Monitor**, créer les **MON** et **MGR** manquants sur chaque nœud. L’assistant a normalement déjà créé les premiers sur `pve01`.

![Assistant d’installation de Ceph dans Proxmox](./assets/gui-node-ceph-install-wizard-step0.png)

Sur chaque nœud, identifier le disque dédié à Ceph.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS
```

Dans **Node -> Ceph -> OSD -> Create: OSD**, sélectionner le disque de données vérifié. Répéter sur chaque nœud. **La création de l’OSD initialise le disque sélectionné.** Vérifier sa capacité et son numéro de série avant de confirmer.

```bash
ceph -s
ceph osd tree
```

Vérifier trois MON dans le quorum, un MGR actif avec des secours et au moins un OSD **up** et **in** sur chaque hôte.

## 3. Créer le pool RBD

Dans **Node -> Ceph -> Pools -> Create**, utiliser ces paramètres.

| Champ          | Valeur                                         |
| -------------- | ---------------------------------------------- |
| Name           | `ceph-vm`                                      |
| Size           | `3`                                            |
| Min. Size      | `2`                                            |
| CRUSH Rule     | Règle répliquée avec domaine de panne **host** |
| PG Autoscaler  | **on**                                         |
| Add as Storage | Coché                                          |

![Vue Ceph Pools de Proxmox](./assets/gui-ceph-pools.png)

Dans **Datacenter -> Storage**, vérifier que `ceph-vm` apparaît comme **RBD** et accepte **Disk image**. Contrôler le pool depuis le **Shell**.

```bash
ceph osd pool get ceph-vm size
ceph osd pool get ceph-vm min_size
ceph osd crush rule dump
ceph -s
pvesm status
```

Dans la règle sélectionnée, vérifier une étape **chooseleaf** de type **host**. Attendre **HEALTH_OK** et des PG **active+clean** avant le test.

## 4. Ajouter une VM à HA

Créer une VM Linux de test sauvegardée avec ses disques sur `ceph-vm`, y compris les disques **EFI** et **TPM** si présents. Vérifier que les bridges existent sur les nœuds cibles et éjecter les ISO locales.

Démarrer sur `pve01`. Dans **Datacenter -> HA -> Resources -> Add**, sélectionner la VM et régler **Request State -> started**.

![Ajout d’une VM à HA](./assets/gui-ha-manager-add-resource.png)

Dans le terminal de la **VM Linux**, créer un fichier témoin avant le test.

```bash
date -Is | tee /var/tmp/p27-ceph-test.txt
sync
sha256sum /var/tmp/p27-ceph-test.txt
```

Noter le SHA-256 et vérifier avec `ha-manager status` que la VM tourne sur le nœud choisi pour le test.

## 5. Tester la bascule et remettre le cluster en état

Dans un lab imbriqué, préparer l’accès aux consoles des nœuds survivants. Couper **uniquement la VM hôte pve01** depuis l’hyperviseur du lab pour simuler sa perte. Garder `pve02` et `pve03` en ligne.

Dans le **Shell** d’un survivant.

```bash
pvecm status
ceph -s
ha-manager status
```

1. Vérifier que le cluster Proxmox reste **Quorate** et que le quorum Ceph contient les deux MON survivants. Avec trois répliques réparties sur trois hôtes, un état Ceph dégradé est attendu pendant la panne. La VM doit pouvoir accéder aux données si les PG utiles sont actives et disposent des deux répliques requises.
2. Attendre la reprise HA. La VM doit apparaître **started** sur un survivant. Vérifier le service et recalculer `sha256sum /var/tmp/p27-ceph-test.txt` dans la VM. L’empreinte doit correspondre. Relever la durée de l’interruption.
3. Rallumer `pve01`. Vérifier le retour de son MON et de son OSD. Attendre **HEALTH_OK** et **active+clean** avant un nouveau test.

[Proxmox Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html) · [Proxmox High Availability](https://pve.proxmox.com/pve-docs/chapter-ha-manager.html) · [Captures officielles Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
