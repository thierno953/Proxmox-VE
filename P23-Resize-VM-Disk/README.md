# Proxmox VE 9 – P23 · Resize a VM Disk

Agrandir un disque virtuel dans Proxmox, puis étendre le volume dans **Windows 10**, **Windows 11**, **Windows Server** ou **Ubuntu Server**. Cet exercice ajoute **10 Gio** à un disque de VM. Sauvegarder la VM avant l’opération et vérifier l’espace disponible sur le stockage Proxmox.

## 1. Agrandir le disque dans Proxmox

Dans **VM -> Hardware**, relever le **VM ID** et le nom du disque. Exemple : VM `220`, disque de 32 Gio sur `scsi0`. Identifier le bon disque par sa taille et son emplacement. Si la VM contient plusieurs disques, vérifier leur correspondance dans l’OS invité avant de continuer.

![Liste des disques dans Hardware](./assets/hardware.png)

Dans **Node -> Shell**, coller le bloc et saisir les valeurs relevées. La taille demandée doit être celle **après** agrandissement. Par exemple, pour passer de **32 à 42 Gio**, saisir `42`.

```bash
agrandir_disque_vm() {
    local vmid disque taille confirmation config
    read -r -p "VM ID : " vmid || return 1
    read -r -p "Nom du disque (par exemple scsi0) : " disque || return 1
    read -r -p "Nouvelle taille totale en Gio (par exemple 42) : " taille || return 1
    if [[ ! "$vmid" =~ ^[0-9]+$ ||
          ! "$disque" =~ ^(scsi|virtio|sata|ide)[0-9]+$ ||
          ! "$taille" =~ ^[1-9][0-9]*$ ]]; then
        printf '%s\n' "Saisir un ID, un nom de disque et une taille positive."
        return 1
    fi
    config=$(qm config "$vmid") || return 1
    printf '%s\n' "$config" | grep -E "^(name|$disque):"
    if ! printf '%s\n' "$config" | grep "^$disque:" | grep -qv 'media=cdrom'; then
        printf '%s\n' "Disque introuvable ou lecteur CD/DVD."
        return 1
    fi
    read -r -p "Vérifier la VM et le disque, puis saisir RESIZE : " confirmation || return 1
    [[ "$confirmation" == RESIZE ]] || return 1
    qm disk resize "$vmid" "$disque" "${taille}G"
}
agrandir_disque_vm
```

La même opération est accessible via **VM -> Hardware -> Disk Action -> Resize**. Dans cette fenêtre, **Size Increment** correspond à l’espace à ajouter, donc `10` dans cet exemple. Utiliser une seule méthode.

Attendre **TASK OK** et vérifier la nouvelle taille dans **Hardware**. Dans l’OS invité, redémarrer si le disque affiche encore l’ancienne taille.

## 2. Windows · Étendre le volume C:

Ce bloc s’exécute dans **PowerShell en administrateur à l’intérieur de la VM Windows**. Il affiche la capacité du disque et la disposition de ses partitions, puis agrandit `C:` si de l’espace contigu est disponible.

```powershell
$partition = Get-Partition -DriveLetter C -ErrorAction Stop
Get-Disk -Number $partition.DiskNumber
Get-Partition -DiskNumber $partition.DiskNumber
$limit = Get-PartitionSupportedSize -DriveLetter C -ErrorAction Stop

if ($limit.SizeMax -gt $partition.Size) {
    Resize-Partition -DriveLetter C -Size $limit.SizeMax -ErrorAction Stop
} else {
    Write-Host "C: ne peut pas être étendu. Vérifier la disposition dans Disk Management."
}
Get-Volume -DriveLetter C
```

La procédure graphique se trouve dans **Disk Management -> clic droit sur C: -> Extend Volume**.

![Option Extend Volume dans Windows Disk Management](./assets/windows-extend.png)

Si **Extend Volume** est grisé, ouvrir `diskmgmt.msc`. Une partition **Recovery** entre `C:` et l’espace **Unallocated** empêche l’extension directe. Pour cet exercice, conserver la partition de récupération et arrêter la procédure sur ce disque. Il est possible de créer un volume de données séparé avec l’espace libre.

## 3. Ubuntu Server · Identifier le type d’installation

Exécuter les commandes suivantes **dans la VM Ubuntu**.

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -hT /
```

| Résultat de findmnt et lsblk                                           | Procédure                                                                                        |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Racine ext4 sur une partition, par exemple `/dev/sda2`                 | Section **3A**                                                                                   |
| Racine ext4 sur un LV, par exemple `/dev/mapper/ubuntu--vg-ubuntu--lv` | Section **3B**                                                                                   |
| LUKS, RAID, plusieurs PV dans le VG ou partition non contiguë          | Identifier la disposition avant de poursuivre. Ces exemples couvrent les configurations simples. |

### 3A. Partition ext4 sans LVM

Installer `growpart`. Vérifier que la partition racine est suivie d’espace libre sur le même disque.

```bash
sudo apt update && sudo apt install -y cloud-guest-utils
```

Le bloc détecte la partition montée sur `/` et affiche une simulation. Vérifier la partition et le nouveau secteur de fin, puis saisir **GROW** pour appliquer. Si `growpart` indique **NOCHANGE**, vérifier la taille affichée par `lsblk`. Si la partition a déjà atteint la taille attendue et que seul ext4 doit encore être agrandi, utiliser `sudo resize2fs "$(findmnt -nro SOURCE /)"` après validation.

```bash
agrandir_racine_ext4() {
    local partition disque nom_noyau numero confirmation
    [[ "$(findmnt -nro FSTYPE /)" == ext4 ]] || return 1
    partition=$(findmnt -nro SOURCE /) || return 1
    [[ "$(lsblk -dnro TYPE -- "$partition")" == part ]] || return 1
    disque=$(lsblk -dnro PKNAME -- "$partition") || return 1
    nom_noyau=$(lsblk -dnro KNAME -- "$partition") || return 1
    numero=$(cat "/sys/class/block/$nom_noyau/partition") || return 1
    [[ -b "/dev/$disque" && "$numero" =~ ^[0-9]+$ ]] || return 1
    sudo growpart -N "/dev/$disque" "$numero" || return 1
    read -r -p "Saisir GROW pour agrandir $partition : " confirmation || return 1
    [[ "$confirmation" == GROW ]] || return 1
    sudo growpart "/dev/$disque" "$numero" &&
    sudo resize2fs "$partition" &&
    df -hT /
}
agrandir_racine_ext4
```

### 3B. Racine ext4 sur LVM

Cette procédure suppose **un seul PV**, situé sur la dernière partition du disque agrandi. Relever son **PV Name** ainsi que le LV de la racine.

```bash
sudo apt update && sudo apt install -y cloud-guest-utils
findmnt -no SOURCE,FSTYPE /
sudo pvs -o pv_name,vg_name,pv_size,pv_free
sudo lvs -o lv_path,vg_name,lv_size
sudo vgs -o vg_name,vg_free
```

Si le VG a déjà suffisamment d’espace libre, passer directement au bloc d’extension du LV. Sinon, coller le bloc suivant et entrer le **PV Name**, par exemple `/dev/sda3`. Vérifier la simulation et confirmer.

```bash
agrandir_partition_pv() {
    local pv disque nom_noyau numero confirmation
    read -r -p "PV Name relevé (par exemple /dev/sda3) : " pv || return 1
    [[ -b "$pv" && "$(lsblk -dnro TYPE -- "$pv")" == part ]] || return 1
    sudo pvs -- "$pv" || return 1
    disque=$(lsblk -dnro PKNAME -- "$pv") || return 1
    nom_noyau=$(lsblk -dnro KNAME -- "$pv") || return 1
    numero=$(cat "/sys/class/block/$nom_noyau/partition") || return 1
    [[ -b "/dev/$disque" && "$numero" =~ ^[0-9]+$ ]] || return 1
    sudo growpart -N "/dev/$disque" "$numero" || return 1
    read -r -p "Saisir GROW pour agrandir $pv : " confirmation || return 1
    [[ "$confirmation" == GROW ]] || return 1
    sudo growpart "/dev/$disque" "$numero" &&
    sudo pvresize "$pv" &&
    sudo vgs -o vg_name,vg_free
}
agrandir_partition_pv
```

Si la partition a déjà été agrandie, vérifier sa taille avec `lsblk`, puis lancer `sudo pvresize /dev/sda3` en remplaçant le chemin par le PV vérifié.

Étendre le LV monté sur `/`. Ce bloc réserve **tout l’espace libre du VG** à la racine. Le coller uniquement si cette allocation correspond au lab.

```bash
extension_racine_lvm() {
    local racine confirmation
    [[ "$(findmnt -nro FSTYPE /)" == ext4 ]] || return 1
    racine=$(findmnt -nro SOURCE /) || return 1
    sudo lvs "$racine" || return 1
    sudo vgs -o vg_name,vg_free || return 1
    read -r -p "Allouer tout l’espace libre du VG à la racine ? Saisir EXTEND : " confirmation || return 1
    [[ "$confirmation" == EXTEND ]] || return 1
    sudo lvextend -r -l +100%FREE "$racine" &&
    df -hT /
}
extension_racine_lvm
```

## 4. Le résultat

- Sous Windows `Get-Volume -DriveLetter C`.
- Sous Ubuntu `df -hT /`

[Manuel qm de Proxmox VE](https://pve.proxmox.com/pve-docs/qm.1.html) · [Microsoft Learn – Extend a volume](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/extend-a-basic-volume) · [Manuel growpart](https://manpages.ubuntu.com/manpages/noble/en/man1/growpart.1.html) · [Captures WunderTech](https://www.wundertech.net/how-to-increase-vm-disk-size-in-proxmox/)
