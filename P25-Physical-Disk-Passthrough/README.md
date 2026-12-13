# Proxmox VE 9 – P25 · Pass a Physical Disk Through to a VM

Attribuer un disque physique dédié à une VM QEMU sous Linux ou Windows. Proxmox ouvre le disque par son identifiant `/dev/disk/by-id/` et le présente à la VM comme disque **SATA**. Cette procédure s’applique à un nœud autonome avec une VM de test.

## 1. Identifier le disque et la VM

Dans **Node -> Shell**, coller le bloc.

```bash
qm list
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS
ls -l /dev/disk/by-id/
pvesm status
```

Noter le **VM ID**, la capacité et le **numéro de série du disque**. Choisir le lien qui correspond au disque entier, sans suffixe `-partN`.

**Réserver le disque à une seule VM.** Vérifier qu’il est étranger au disque système, à un stockage Proxmox, à un pool ZFS, à LVM, à RAID et aux autres VM, même arrêtées. Sauvegarder les données existantes ailleurs avant de poursuivre. Arrêter proprement la VM cible avec **Shutdown** et attendre **Stopped**.

## 2. Attacher le disque

Dans **VM -> Hardware**, vérifier que le port **sata1** est libre. L’exemple utilise ce port comme disque secondaire.

![Onglet Hardware et liste des périphériques de la VM dans Proxmox](./assets/hardware.png)

Dans **Node -> Shell**, coller le bloc complet. Saisir le **VM ID** et le **chemin complet** du lien `by-id`. Le bloc affiche le nom de la VM et le numéro de série du disque avant confirmation.

```bash
attacher_disque_physique() {
    local vmid disque configuration volumes confirmation
    read -r -p "VM ID : " vmid || return 1
    read -r -p "Chemin complet /dev/disk/by-id/ : " disque || return 1
    if [[ ! "$vmid" =~ ^[0-9]+$ || "$disque" != /dev/disk/by-id/* ||
          ! -b "$disque" || "$(lsblk -dnro TYPE -- "$disque")" != disk ]]; then
        printf '%s\n' "Saisir un VM ID valide et le lien by-id d’un disque entier."
        return 1
    fi

    configuration=$(qm config "$vmid") || return 1
    if [[ "$(qm status "$vmid")" != 'status: stopped' ]] ||
       grep -qE '^(sata1:|template: 1$)' <<< "$configuration"; then
        printf '%s\n' "La VM doit être arrêtée, sata1 libre et la VM distincte d’un template."
        return 1
    fi

    volumes=$(lsblk -P -o TYPE,FSTYPE,MOUNTPOINTS -- "$disque") || return 1
    if grep -Eq 'MOUNTPOINTS="[^"]|FSTYPE="(LVM2_member|linux_raid_member|zfs_member|swap)"' <<< "$volumes" ||
       grep -Eqv '^TYPE="(disk|part)" ' <<< "$volumes"; then
        printf '%s\n' "Disque monté, utilisé ou membre d’un stockage. Vérifier lsblk."
        return 1
    fi
    if grep -RFq -- "$disque" /etc/pve/nodes/ 2>/dev/null; then
        printf '%s\n' "Ce chemin figure déjà dans la configuration d’une VM."
        return 1
    fi

    grep '^name:' <<< "$configuration"
    lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS -- "$disque" || return 1
    read -r -p "Après vérification, saisir ATTACH pour attribuer ce disque : " confirmation || return 1
    [[ "$confirmation" == ATTACH ]] || return 1
    qm set "$vmid" --sata1 "$disque,backup=0" &&
    qm config "$vmid" | grep '^sata1:'
}
attacher_disque_physique
```

Le contrôle par chemin complète la vérification manuelle. Un même disque peut avoir plusieurs alias. Vérifier la capacité et le numéro de série même si le bloc accepte le chemin.

Dans **Hardware**, vérifier la ligne **Hard Disk (sata1)**. Dans **Options -> Boot Order**, garder le disque système en premier. Cliquer sur **Start**.

## 3. Vérifier dans la VM

**VM Linux**, dans le terminal invité.

```bash
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS
```

**VM Windows**, dans PowerShell en administrateur.

```powershell
Get-Disk | Format-Table Number,FriendlyName,PartitionStyle,OperationalStatus,Size
```

Vérifier que le disque apparaît avec la capacité attendue. Si le disque contient déjà des données, conserver les partitions existantes. Dans Windows, une invitation **Initialize Disk** doit être annulée tant que le disque et son contenu n’ont pas été vérifiés.

## 4. Sauvegarde et retrait

- L’option `backup=0` exclut ce disque de la sauvegarde VZDump. Sauvegarder ses données séparément depuis l’OS invité. La VM dépend de ce disque sur ce nœud.
- Pour détacher le disque, fermer les applications qui l’utilisent, arrêter la VM et vérifier qu’elle est **Stopped**. Dans **Hardware**, sélectionner **Hard Disk (sata1) -> Detach**. Vérifier que le disque n’est plus attaché avant de le retirer physiquement. Si une entrée **Unused Disk** reste visible, la laisser en place pendant la vérification.
- Pour le portfolio, capturer la ligne **sata1** dans Proxmox et la capacité reconnue dans l’OS invité. Masquer le numéro de série si la capture est publique.

[Documentation Proxmox sur les disques physiques](<https://pve.proxmox.com/wiki/Passthrough_Physical_Disk_to_Virtual_Machine_(VM)>) · [Manuel qm](https://pve.proxmox.com/pve-docs/qm.1.html) · [Capture officielle Proxmox](https://github.com/proxmox/pve-docs/blob/master/images/screenshot/gui-cloudinit-hardware.png)
