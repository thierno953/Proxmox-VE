# Proxmox VE 9 – P17 · Set Up a ZFS Mirror and Replace a Failed Disk

Création d’un **miroir ZFS à deux disques** pour les VM, puis remplacement d’un disque défaillant. Le système Proxmox est installé sur un disque séparé. Pour un disque de démarrage du pool `rpool`, suivre la procédure Proxmox dédiée, qui couvre aussi les partitions de démarrage.

## 1. Identifier les deux disques

Dans **Node -> Disks**, relever la capacité et le numéro de série des deux disques de données. Depuis **Node -> Shell**, vérifier la liste et les identifiants persistants.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS
ls -l /dev/disk/by-id/
```

**La création du pool efface les disques sélectionnés.** Utiliser deux disques dédiés dont le contenu peut être effacé. Conserver une sauvegarde indépendante du miroir.

## 2. Créer le miroir

Ouvrir **Node -> Disks -> ZFS -> Create: ZFS**.

![Menu ZFS du nœud Proxmox](./assets/disks-zfs.png)

| Champ       | Valeur                               |
| ----------- | ------------------------------------ |
| Name        | `tank-vm`                            |
| RAID Level  | **Mirror**                           |
| Disks       | Les deux disques de données vérifiés |
| Add Storage | Coché                                |

Cliquer sur **Create** et attendre **TASK OK**. La capture montre le même formulaire avec **RAIDZ**. Sélectionner **Mirror** pour cet exemple.

![Formulaire de création du pool ZFS](./assets/create-zfs.png)

```bash
zpool status tank-vm
pvesm status
```

Vérifier que le pool est **ONLINE** et qu’un vdev `mirror-0` contient deux membres **ONLINE**. Le stockage doit aussi être visible sous **Datacenter -> Storage**.

## 3. Identifier le membre défaillant

```bash
zpool status -P tank-vm
zpool status -g tank-vm
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS
```

Relever l’identifiant **GUID du membre défaillant** dans la sortie de `zpool status -g`, sous le miroir, et vérifier que l’autre membre est **ONLINE**. Comparer les numéros de série avec l’inventaire physique. Arrêter le serveur avant de retirer un disque si le matériel ne permet pas le remplacement à chaud.

## 4. Remplacer le disque

Installer un disque vierge d’une capacité au moins égale à celui remplacé. Relever son **chemin de disque entier** sous `/dev/disk/by-id/` et vérifier son numéro de série. Sélectionner un lien sans suffixe `-partN`.

Dans **Node -> Shell**, coller le bloc complet. Il demande le GUID du membre défaillant, le chemin du nouveau disque, puis une confirmation après affichage de son numéro de série.

```bash
remplacer_disque_zfs() {
    local ancien nouveau confirmation
    read -r -p "GUID du membre défaillant : " ancien || return 1
    read -r -p "Chemin /dev/disk/by-id/ du disque neuf : " nouveau || return 1
    if [[ ! "$ancien" =~ ^[0-9]+$ || "$nouveau" != /dev/disk/by-id/* ||
          ! -b "$nouveau" || "$(lsblk -dnro TYPE -- "$nouveau")" != disk ]]; then
        printf '%s\n' "GUID ou chemin de disque entier invalide."
        return 1
    fi
    zpool status -g tank-vm || return 1
    lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS -- "$nouveau" || return 1
    read -r -p "Taper REPLACE après vérification : " confirmation || return 1
    [[ "$confirmation" == REPLACE ]] || return 1
    zpool replace tank-vm "$ancien" "$nouveau"
}
remplacer_disque_zfs
```

Si ZFS refuse le remplacement, examiner le message et vérifier l’usage du nouveau disque. Conserver la commande sans option `-f`.

## 5. Vérifier la reconstruction

```bash
watch -n 5 zpool status tank-vm
```

Pendant le **resilver**, attendre la fin de la reconstruction. Valider que le pool et les deux membres sont **ONLINE**, que le dernier resilver s’est terminé avec **0 errors** et que le stockage est actif dans Proxmox. Quitter `watch` avec **Ctrl+C**.

[ZFS sur Proxmox VE et remplacement d’un disque de démarrage](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#sysadmin_zfs) · [OpenZFS zpool replace](https://openzfs.github.io/openzfs-docs/man/8/zpool-replace.8.html) · [Captures d’Antoine Jovelin](https://wiki.jovelinantoine.fr/Virtualisation/proxmox/Cluster-PVE-ZFS-Replication)
