# Proxmox VE – P7 · Ajouter un disque physique ou USB

## 1. Identifier le disque

Connecte le disque au serveur Proxmox. Ouvre **Nœud -> Disks** et repère-le par sa capacité, son modèle et son numéro de série. Au besoin, vérifie dans **Shell**.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
```

**Attention. Wipe Disk et Create: Directory entraînent la perte des données du disque sélectionné. Vérifie que tu as sélectionné le bon disque et sauvegardé ce que tu veux garder.** Pour un disque ext4 dont tu veux garder les fichiers, passe à la section 4.

## 2. Créer le stockage

1. Si tu veux réutiliser un disque dont tu peux effacer le contenu et qu’il n’apparaît pas dans la liste des disques disponibles, sélectionne-le dans **Nœud -> Disks -> Wipe Disk**. Vérifie encore sa taille et son numéro de série avant de confirmer.
2. Ouvre **Nœud -> Disks -> Directory -> Create: Directory**.

![Menu Directory et bouton Create: Directory](./assets/menu-directory.png)

3. Sélectionne le disque, choisis **ext4**, donne-lui le nom `disque-local` et coche **Add Storage**. Clique sur **Create** et attends **TASK OK**.

![Choix du disque, d’ext4 et de l’option Add Storage](./assets/create-directory.png)

## 3. Choisir le contenu et vérifier

Dans **Datacenter -> Storage -> disque-local -> Edit**, règle **Content** sur **VZDump backup file** pour les sauvegardes ou **ISO image** pour les ISO. Pour un disque USB amovible, utilise-le pour ces fichiers et garde les disques des VM sur un stockage fixe.

```bash
findmnt --mountpoint /mnt/pve/disque-local
pvesm status
```

Vérifie que le disque est monté et que le stockage est **active**. Pour tester une sauvegarde, ouvre **VM -> Backup -> Backup now**, choisis `disque-local`, puis vérifie que l’archive apparaît dans **Backups**.

![Stockage Directory accessible dans le nœud Proxmox](./assets/stockage.png)

Les captures illustrent un stockage nommé `ISOs`. Les commandes utilisent `disque-local`.

## 4. Réutiliser un disque ext4 sans formater

Si la partition ext4 contient des fichiers à garder, relève son **UUID** avec `lsblk -f` et crée le point de montage.

```bash
mkdir -p /mnt/pve/disque-local
```

```bash
blkid /dev/sdb1
```

Ajoute cette ligne dans `/etc/fstab` en remplaçant `UUID_DE_LA_PARTITION` par celui de la partition ext4.

```bash
nano /etc/fstab
```

```fstab
UUID=UUID_DE_LA_PARTITION /mnt/pve/disque-local ext4 defaults,nofail 0 2
```

Monte le disque, vérifie le montage, puis ajoute le stockage. Utilise un identifiant et un chemin disponibles.

```bash
systemctl daemon-reload
mount /mnt/pve/disque-local &&
findmnt --mountpoint /mnt/pve/disque-local &&
pvesm add dir disque-local --path /mnt/pve/disque-local --content backup,iso \
  --is_mountpoint 1 --nodes "$(hostname -s)"
```

L’option `is_mountpoint` rend le stockage indisponible si le disque est absent. Avant de retirer un disque USB, attends la fin des tâches, désactive son stockage dans Proxmox et démonte-le avec `umount /mnt/pve/disque-local`. Débranche-le après la réussite du démontage.

[Documentation Proxmox sur le stockage Directory](https://pve.proxmox.com/pve-docs/chapter-pvesm.html#storage_directory) · [Captures Virtualization Howto](https://www.virtualizationhowto.com/ebook/proxmox-home-lab-guide-2024.pdf#page=97)
