# Proxmox VE 9 – P28 · Replace a Failed Ceph Node

Remplacer un nœud définitivement hors service dans le cluster Ceph du P27. L’exemple conserve le pool RBD `ceph-vm` avec **Size = 3**, **Min. Size = 2** et un domaine de panne CRUSH de type **host**.

| Nœud    | IP d’exemple    | Rôle                                           |
| ------- | --------------- | ---------------------------------------------- |
| `pve01` | `192.168.10.15` | Nœud défaillant, hors ligne et isolé           |
| `pve02` | `192.168.10.16` | Nœud sain, console utilisée pour les commandes |
| `pve03` | `192.168.10.17` | Nœud sain                                      |
| `pve04` | `192.168.10.18` | Nouveau nœud, nom et IP distincts              |

Le lab du P27 utilise un OSD par nœud et trois votes Proxmox sans QDevice. Laisser l’ancien nœud éteint et isolé pendant toute l’intervention. Conserver une sauvegarde indépendante du stockage Ceph et préparer un disque vierge pour le nouvel OSD.

## 1. Vérifier l’état depuis un survivant

Sur **pve02 -> Shell**, copier-coller.

```bash
pvecm status
pvecm nodes
ceph -s
ceph health detail
ceph quorum_status --format json-pretty
ceph osd tree
ha-manager status
```

Vérifier **Quorate: Yes**, les deux MON survivants dans le quorum Ceph et les OSD survivants **up**. Des PG dégradées sont attendues après la panne. Si des PG sont **inactive**, des objets sont **unfound**, ou le quorum est perdu, résoudre cet incident avant toute suppression. Noter le nom du MON et l’ID numérique de l’OSD de `pve01`.

## 2. Joindre le nouveau nœud

Installer Proxmox VE 9 sur `pve04` avec une version compatible, une IP fixe et une horloge synchronisée. Le nouveau nœud doit être autonome et vide de VM et de conteneurs.

Sur `pve02`, copier **Datacenter -> Cluster -> Join Information**. Sur `pve04`, ouvrir **Datacenter -> Cluster -> Join Cluster**, coller les informations et sélectionner l’adresse locale pour **Link 0**. Vérifier ensuite `pvecm status`. À ce stade, le cluster compte temporairement quatre membres et trois nœuds en ligne. Maintenir les trois nœuds sains disponibles pendant l’intervention.

![Fenêtre Join Cluster de Proxmox](./assets/cluster-join.png)

## 3. Ajouter les services Ceph sur pve04

1. Installer la même version de Ceph que sur les survivants via **Node -> Ceph -> Install Ceph**. Utiliser la configuration du cluster Ceph existant.
2. Sur `pve04`, créer un **MON** et un **MGR** via **Node -> Ceph -> Monitor**. Vérifier que le nouveau MON rejoint le quorum avant de retirer l’ancien.
3. Identifier le disque vierge de `pve04` par sa taille et son numéro de série. Dans **Node -> Ceph -> OSD -> Create: OSD**, sélectionner ce disque. La création initialise le disque sélectionné.

![État des OSD Ceph dans Proxmox](./assets/ceph-osd.png)

Sur **pve02 -> Shell**, reprendre les vérifications.

```bash
ceph -s
ceph osd tree
ceph osd pool get ceph-vm size
ceph osd pool get ceph-vm min_size
```

Vérifier que le nouvel OSD est **up/in**, que sa classe de disque correspond à la règle CRUSH du pool si celle-ci filtre une classe, et que `pve04` est éligible au stockage RBD dans **Datacenter -> Storage**.

## 4. Retirer l’ancien OSD après reconstruction

Sur **pve02 -> Shell**, afficher l’arbre et relever l’ID de l’OSD qui se trouve sous **host pve01**. Vérifier qu’il est **down**. S’il est encore **in**, le marquer **out** pour permettre la reconstruction sur les hôtes disponibles. Ce bloc demande l’ID et une confirmation.

```bash
ceph osd tree
read -r -p "ID numérique de l’OSD down sous pve01 : " osd
if [[ "$osd" =~ ^[0-9]+$ ]]; then
    read -r -p "Saisir OUT après avoir vérifié l’hôte et l’OSD : " confirmation
    if [[ "$confirmation" == OUT ]]; then
        ceph osd out "$osd"
    fi
fi
```

Attendre la fin de la reconstruction. Exécuter `ceph -s` et vérifier que les PG sont **active+clean**. Si la reconstruction ne se termine pas, vérifier la capacité, les règles CRUSH et les OSD avant de poursuivre.

**La purge retire définitivement l’ancien OSD du cluster.** La lancer uniquement si l’ID a été vérifié et si Ceph confirme qu’il peut être retiré.

```bash
ceph osd tree
read -r -p "ID de l’ancien OSD pve01 à purger : " osd
if [[ "$osd" =~ ^[0-9]+$ ]] && ceph osd safe-to-destroy "$osd"; then
    read -r -p "Saisir PURGE pour confirmer la suppression de cet OSD : " confirmation
    if [[ "$confirmation" == PURGE ]]; then
        ceph osd purge "$osd" --yes-i-really-mean-it
    fi
fi
```

## 5. Retirer l’ancien MON et le nœud Proxmox

Vérifier le nom de l’ancien MON avec `ceph mon dump`. Si son identifiant est bien `pve01` et que les MON `pve02`, `pve03` et `pve04` sont dans le quorum, retirer l’ancien MON depuis **pve02 -> Shell**.

```bash
ceph mon remove pve01
ceph quorum_status --format json-pretty
```

Vérifier aussi `/etc/pve/ceph.conf` sur le nœud survivant. Après un retrait via la CLI Ceph, si l’ancienne adresse est encore dans `mon_host`, sauvegarder le fichier et retirer uniquement l’adresse de `pve01` de cette liste. Conserver les adresses des trois MON survivants et retirer la section `[mon.pve01]` si elle existe.

```bash
cp -a /etc/pve/ceph.conf "/root/ceph.conf-p28-$(date +%F-%H%M%S).bak"
nano /etc/pve/ceph.conf
```

Dans **Datacenter**, vérifier les règles **HA**, restrictions de stockage et éventuelles tâches de réplication qui référencent encore `pve01`. Vérifier une dernière fois que `pve01` est hors ligne et isolé, puis le retirer depuis **pve02 -> Shell**.

```bash
pvecm delnode pve01
pvecm status
pvecm nodes
```

Si le retrait échoue, contrôler l’état du cluster avant de relancer. Réinstaller l’ancien nœud avant de le reconnecter comme nouvel hôte.

## 6. Valider le remplacement

```bash
ceph -s
ceph osd tree
pvesm status
ha-manager status
```

Vérifier **trois nœuds Proxmox**, **trois MON dans le quorum**, les OSD des trois hôtes **up/in**, les PG **active+clean** et le stockage RBD actif. Dans la VM de test, vérifier le service et comparer le SHA-256 du fichier témoin créé au P27. Le pool doit toujours afficher **Size = 3** et **Min. Size = 2**.

[Proxmox Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html) · [Retrait d’un nœud Proxmox](https://github.com/proxmox/pve-docs/blob/master/pvecm.adoc) · [Ceph safe-to-destroy et purge](https://docs.ceph.com/en/latest/man/8/ceph/) · [Captures officielles Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
