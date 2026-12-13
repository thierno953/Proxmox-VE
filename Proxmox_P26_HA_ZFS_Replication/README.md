# Proxmox VE 9 – P26 · High Availability with ZFS Replication

Tester la reprise automatique d’une VM après la perte d’un nœud. Chaque nœud possède son **stockage ZFS local**. Proxmox réplique les disques à intervalles réguliers. En cas de panne, la VM redémarre avec la dernière copie reçue. Les écritures effectuées depuis cette copie peuvent être perdues.

| Élément                      | Exemple                                         |
| ---------------------------- | ----------------------------------------------- |
| Source                       | `pve01`                                         |
| Destination                  | `pve02`                                         |
| Vote externe                 | QDevice du P13, disponible pendant tout le test |
| Pool ZFS local               | `tank-vm` sur les deux nœuds                    |
| ID du stockage Proxmox       | `zfs-ha` sur les deux nœuds                     |
| VM                           | Une VM Linux de test sauvegardée                |
| Planification de réplication | `*/15` (toutes les 15 minutes)                  |

## 1. Vérifier le quorum et le stockage

Sur **chacun des deux nœuds -> Shell**, copier-coller.

```bash
pvecm status
zpool status tank-vm
pvesm status
```

Vérifier **Quorate: Yes**, **Expected votes: 3** et **Total votes: 3**. Le pool doit être **ONLINE** et la destination doit avoir assez d’espace libre.

Si les pools existent déjà mais que le stockage Proxmox n’est pas encore déclaré, ouvrir **Datacenter -> Storage -> Add -> ZFS**. Saisir **ID -> zfs-ha**, **ZFS Pool -> tank-vm**, **Content -> Disk image**. Autoriser les deux nœuds et garder le stockage local. Réutiliser la définition si elle existe. Les deux pools `tank-vm` sont physiquement distincts.

Créer une VM de test sur ce stockage ou déplacer ses disques avec **VM -> Hardware -> Disk Action -> Move Storage**. Vérifier aussi les disques EFI ou TPM s’ils existent et repérer les disques exclus de la réplication. Éjecter les ISO locales, retirer les périphériques attachés à un seul nœud et vérifier que le bridge réseau de la VM existe sur `pve02`.

## 2. Créer la réplication et vérifier la première copie

Dans **VM sur pve01 -> Replication -> Add**, sélectionner **Target -> pve02** et **Schedule -> `*/15`**. Enregistrer.

![Création d’une tâche de réplication Proxmox](./assets/add-replication.png)

Dans le **terminal de la VM Linux**, créer le fichier témoin avant de lancer une réplication.

```bash
date -Is | tee /var/tmp/p26-avant-replication.txt
sync
```

Dans **VM -> Replication**, sélectionner la tâche et cliquer sur **Schedule now**. Attendre la fin de la copie. Vérifier **Last Sync** et le résultat dans **Log**. Dans **pve01 -> Shell**, afficher l’état.

```bash
pvesr status
```

Continuer après une réplication réussie et vérifier que l’heure de **Last Sync** est postérieure à la création du fichier témoin.

## 3. Activer HA pour la VM

Ouvrir **Datacenter -> HA -> Resources -> Add**, sélectionner la VM et régler **Request State -> started**.

![Ajout de la VM comme ressource HA](./assets/add-ha.png)

Dans **pve01 -> Shell**, vérifier que la VM est **started** sur `pve01`.

```bash
ha-manager status
```

## 4. Tester le failover

Ce test est prévu pour un lab où les deux nœuds Proxmox sont virtualisés. Garder `pve02` et le QDevice en ligne. Préparer l’accès à l’interface de `pve02` avant la panne simulée. Vérifier que la prochaine réplication est suffisamment éloignée pour créer le second fichier et déclencher la panne avant son exécution.

Dans le **terminal de la VM Linux**, exécuter ce bloc.

```bash
date -Is | tee /var/tmp/p26-apres-replication.txt
sync
```

Relever l’heure, puis couper **uniquement la VM hôte pve01** depuis l’hyperviseur du lab. Cela simule une panne brutale. Laisser HA effectuer la reprise automatique.

Dans **pve02 -> Shell**, surveiller le quorum et l’état de la VM.

```bash
pvecm status
ha-manager status
```

Attendre **Quorate: Yes** et la ressource **started** sur `pve02`. Noter l’heure de reprise et vérifier le retour du service. Dans la **Console** de la VM, ouvrir le terminal invité et vérifier les fichiers.

```bash
cat /var/tmp/p26-avant-replication.txt
if [ -f /var/tmp/p26-apres-replication.txt ]; then
    cat /var/tmp/p26-apres-replication.txt
else
    printf '%s\n' 'Le second fichier est absent de la copie restaurée.'
fi
```

Le premier fichier doit être présent. Le second peut manquer s’il a été créé après la dernière copie et qu’aucune autre réplication n’a abouti. Comparer les heures avec le journal de réplication avant de conclure.

## 5. Rétablir le cluster

Rallumer `pve01`. Vérifier le quorum, l’emplacement actuel de la VM et le sens de la réplication dans **VM -> Replication**. Attendre une réplication réussie avant de déplacer à nouveau la VM via Proxmox. Si la tâche indique une erreur, consulter son journal et conserver comme référence les données de la VM actuellement en service.

[Proxmox Storage Replication](https://github.com/proxmox/pve-docs/blob/master/pvesr.adoc) · [Proxmox High Availability](https://pve.proxmox.com/pve-docs/chapter-ha-manager.html) · [Captures officielles Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
