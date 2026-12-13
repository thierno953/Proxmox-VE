# Proxmox VE 9 – P19 · Resize local and local-lvm

Ce guide concerne une installation Proxmox VE standard sur **LVM**, avec `local` sur le système de fichiers racine ext4 ou XFS. Sauvegarder les VM et la configuration du nœud sur un autre stockage avant toute modification.

| Stockage Proxmox | Type                                      | Volume utilisé dans cet exemple |
| ---------------- | ----------------------------------------- | ------------------------------- |
| `local`          | **Directory**, chemin `/var/lib/vz`       | `pve/root`                      |
| `local-lvm`      | **LVM-Thin**, disques de VM et conteneurs | `pve/data`                      |

![Types Directory et LVM-Thin dans Add Storage](./assets/storage-types.png)

## 1. Vérifier la configuration et l’espace libre

Dans **Node -> Shell**, exécuter ce bloc.

```bash
pvesm status
cat /etc/pve/storage.cfg
findmnt --target /var/lib/vz
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
pvs -o pv_name,vg_name,pv_size,pv_free
vgs -o vg_name,vg_size,vg_free
lvs -o vg_name,lv_name,lv_size,segtype,data_percent,metadata_percent
```

Vérifier que `/var/lib/vz` se trouve sur `pve/root` et que `local-lvm` pointe sur le thin pool `pve/data`. La colonne **VFree** indique l’espace à répartir. Par exemple, pour ajouter **10 Gio** à `local` et **20 Gio** à `local-lvm`, prévoir plus de **30 Gio** libres pour garder une réserve dans le VG.

## 2. Agrandir local (+10 Gio)

Si **VFree** est suffisant, exécuter ce bloc. L’option `-r` agrandit aussi le système de fichiers.

```bash
lvextend -r -L +10G /dev/pve/root
df -h /var/lib/vz
```

Vérifier que la taille a augmenté. En cas d’erreur, relire la taille du LV et celle du système de fichiers avant toute nouvelle tentative. Relancer une commande avec `+10G` allouerait 10 Gio supplémentaires si le premier agrandissement du LV a déjà réussi.

## 3. Agrandir local-lvm (+20 Gio)

Si le groupe `pve` dispose encore de l’espace nécessaire, agrandir le **thin pool**.

```bash
lvextend -L +20G /dev/pve/data
lvs -o lv_name,lv_size,segtype,data_percent,metadata_percent pve
pvesm status
```

Dans **Node -> local-lvm -> Summary**, vérifier la nouvelle capacité. Surveiller les colonnes **Data%** et **Meta%**. Les disques virtuels des VM gardent leur taille actuelle.

## 4. Ajouter de la capacité si VFree est insuffisant

Si le disque a déjà été agrandi et que l’espace libre est contigu après la partition LVM, agrandir cette partition, puis le PV. Exemple réservé à un lab où **pvs** confirme que `/dev/sda3` appartient au VG `pve` et où cette partition est la dernière du disque. Adapter le disque et le numéro de partition après vérification.

```bash
apt update && apt install -y cloud-guest-utils
growpart -N /dev/sda 3
```

Vérifier que la simulation agrandit la partition attendue sans changer son secteur de début. Appliquer, puis vérifier que le noyau voit la nouvelle taille.

```bash
growpart /dev/sda 3 && lsblk /dev/sda
```

Quand `/dev/sda3` affiche la nouvelle taille, exécuter ce bloc et reprendre les sections 2 ou 3 selon le besoin.

```bash
pvresize /dev/sda3 && vgs -o vg_name,vg_size,vg_free
```

Si le VG est plein et que le disque ne peut pas être agrandi, une redistribution depuis `local-lvm` exige de déplacer ou sauvegarder les volumes, de recréer le thin pool à la taille voulue, puis de restaurer les données. Un thin pool LVM ne peut pas être réduit en place avec `lvreduce`.

[Configuration LVM de Proxmox](https://github.com/proxmox/pve-docs/blob/master/pve-installation.adoc) · [Manuel lvextend](https://manpages.debian.org/trixie/lvm2/lvextend.8.en.html) · [Capture officielle Proxmox](https://github.com/proxmox/pve-docs/blob/master/images/screenshot/gui-storage-add-wizard.png)
