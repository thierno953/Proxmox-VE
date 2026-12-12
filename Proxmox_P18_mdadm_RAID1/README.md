# Proxmox VE 9 – P18 · Create a RAID 1 with mdadm and Replace a Failed Disk

Création d’un RAID 1 Linux avec deux disques de données, montage en ext4 et ajout comme stockage **Directory** dans Proxmox VE. L’OS Proxmox reste sur un disque séparé. Ce montage mdadm est destiné à un lab. Pour un RAID logiciel pris en charge par Proxmox, voir le miroir ZFS du P17.

## 1. Identifier les disques

Dans **Node -> Shell**, avec le compte root.

```bash
apt update && apt install -y mdadm
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS
ls -l /dev/disk/by-id/
```

Repérer deux disques entiers vierges par leur numéro de série. Utiliser les chemins `/dev/disk/by-id/` sans suffixe `-partN`. **La création du RAID et le formatage écrivent sur les disques sélectionnés. Vérifier les numéros de série et conserver une sauvegarde indépendante.**

## 2. Créer le RAID 1 et formater

Coller le bloc complet et saisir les deux chemins. La confirmation finale permet de vérifier les numéros de série avant la création.

```bash
creer_raid1() {
    local disque1 disque2 disque type signatures confirmation
    read -r -p "Chemin by-id du premier disque : " disque1 || return 1
    read -r -p "Chemin by-id du second disque : " disque2 || return 1
    for disque in "$disque1" "$disque2"; do
        [[ "$disque" == /dev/disk/by-id/* && -b "$disque" ]] || return 1
        type=$(lsblk -nro TYPE -- "$disque") || return 1
        signatures=$(wipefs --no-act --noheadings -- "$disque") || return 1
        if [[ "$type" != disk || -n "$signatures" ]]; then
            printf '%s\n' "Disque avec partition, signature ou périphérique dépendant : $disque"
            return 1
        fi
        lsblk -d -o NAME,SIZE,MODEL,SERIAL -- "$disque" || return 1
    done
    [[ "$(readlink -f "$disque1")" != "$(readlink -f "$disque2")" ]] || return 1
    [[ ! -e /dev/md/pve-data && ! -L /dev/md/pve-data ]] || return 1
    read -r -p "Saisir CREATE pour initialiser ces deux disques : " confirmation || return 1
    [[ "$confirmation" == CREATE ]] || return 1
    mdadm --create /dev/md/pve-data --name=pve-data --level=1 --raid-devices=2 "$disque1" "$disque2"
}
creer_raid1
```

Après la réussite de la création, vérifier l’ensemble et le formater **une seule fois**. La synchronisation initiale est visible dans `/proc/mdstat`.

```bash
mdadm --detail /dev/md/pve-data
cat /proc/mdstat
```

```bash
mkfs.ext4 -L pve-mdraid /dev/md/pve-data
```

## 3. Conserver le montage et ajouter le stockage

Afficher la ligne **ARRAY** et la recopier une seule fois dans `/etc/mdadm/mdadm.conf`. Si l’UUID du RAID y figure déjà, conserver une seule entrée.

```bash
mdadm --detail --brief /dev/md/pve-data
nano /etc/mdadm/mdadm.conf
```

Créer le répertoire et afficher la ligne à ajouter une seule fois dans `/etc/fstab`. L’UUID utilisé ici est celui d’ext4.

```bash
mkdir -p /mnt/pve/mdraid-data
uuid=$(blkid -s UUID -o value /dev/md/pve-data) &&
printf 'UUID=%s /mnt/pve/mdraid-data ext4 defaults,nofail 0 2\n' "$uuid"
nano /etc/fstab
```

Monter et déclarer le stockage pour les disques de VM et les ISO. `is_mountpoint` empêche Proxmox d’utiliser le répertoire si le RAID n’est pas monté.

```bash
systemctl daemon-reload
mount /mnt/pve/mdraid-data &&
findmnt --mountpoint /mnt/pve/mdraid-data &&
pvesm add dir mdraid-data --path /mnt/pve/mdraid-data --content images,iso \
  --is_mountpoint 1 --nodes "$(hostname -s)"
```

Vérifier `pvesm status` et **Datacenter -> Storage**. Le stockage est de type **Directory**, comme dans l’assistant ci-dessous.

![Type de stockage Directory dans Add Storage](./assets/storage.png)

## 4. Remplacer un disque défaillant

```bash
cat /proc/mdstat
mdadm --detail /dev/md/pve-data
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS
```

Vérifier que l’autre membre est actif. Si le membre à remplacer est encore détecté et marqué **faulty**, le retirer de l’ensemble. S’il est encore actif mais doit être remplacé, utiliser **--fail** puis **--remove** après avoir vérifié son numéro de série. Si le membre apparaît déjà comme **removed**, passer à l’ajout.

```bash
read -r -p "Chemin by-id du membre défaillant encore détecté : " ancien
mdadm --detail /dev/md/pve-data
lsblk -d -o NAME,SIZE,MODEL,SERIAL -- "$ancien"
```

Pour un membre **faulty**, exécuter `mdadm /dev/md/pve-data --remove "$ancien"`. Pour un membre **encore actif** et identifié avec certitude, exécuter le bloc suivant.

```bash
mdadm /dev/md/pve-data --fail "$ancien" &&
mdadm /dev/md/pve-data --remove "$ancien"
```

Installer un disque vierge de capacité au moins égale à l’ancien. Si le matériel ne permet pas le remplacement à chaud, arrêter le serveur avant l’échange. Après redémarrage, vérifier l’état du RAID avant de poursuivre.

```bash
read -r -p "Chemin by-id du nouveau disque entier : " nouveau
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS -- "$nouveau"
wipefs --no-act -- "$nouveau"
```

Après vérification du numéro de série, de l’absence de partition et de signature, ajouter le disque.

```bash
mdadm /dev/md/pve-data --add "$nouveau"
watch -n 5 cat /proc/mdstat
```

Attendre la fin de la reconstruction et vérifier **[UU]**. Quitter avec **Ctrl+C**. Confirmer **Active Devices : 2** avec `mdadm --detail /dev/md/pve-data` et vérifier que le stockage reste actif avec `pvesm status`. Le système de fichiers existant est conservé pendant le remplacement.

[Manuel Debian mdadm](https://manpages.debian.org/trixie/mdadm/mdadm.8.en.html) · [Stockage Directory Proxmox](https://pve.proxmox.com/pve-docs/chapter-pvesm.html#storage_directory) · [Capture officielle Proxmox](https://github.com/proxmox/pve-docs/blob/master/images/screenshot/gui-storage-add-wizard.png)
