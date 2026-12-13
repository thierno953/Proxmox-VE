# Proxmox VE – P10 · Move a VM Between Proxmox Nodes Without a Cluster

Transfert d’une VM QEMU entre deux hôtes Proxmox VE indépendants par **Backup -> Copy -> Restore**. La VM source reste arrêtée entre la sauvegarde et la validation sur la cible.

## 1. Préparer les deux hôtes

- Vérifier l’espace libre pour l’archive et les disques restaurés. Cet exemple utilise **local** avec le chemin par défaut `/var/lib/vz` pour l’archive et **local-lvm** pour les disques de la VM.
- Vérifier que le **Bridge** et le **VLAN Tag** de la VM existent sur la cible. Relever les dépendances matérielles, comme un périphérique USB ou PCI attribué à la VM.
- Utiliser un **VM ID** libre sur la cible. Pour une VM Windows chiffrée, conserver la clé de récupération BitLocker.

## 2. Sauvegarder la VM sur la source

Arrêter proprement la VM avec **Shutdown** et attendre l’état **Stopped**. Ouvrir **VM -> Backup -> Backup now**, choisir **Storage -> local**, **Mode -> Stop** et **Compression -> ZSTD**. Attendre **TASK OK**.

![Onglet Backup de la VM et bouton Backup now](./assets/backup.jpg)

Dans **Node source -> Shell**, relever le nom exact de l’archive.

```bash
ls -lht /var/lib/vz/dump/vzdump-qemu-*.vma.zst
```

## 3. Copier l’archive sur la cible

Dans **Node cible -> Shell**, coller le bloc complet. Saisir l’IP du nœud source et le nom du fichier relevé à l’étape 2. Le transfert utilise un accès SSH autorisé au compte `root` sur la source. À la première connexion, vérifier l’empreinte SSH avant de l’accepter.

```bash
copier_archive_vm() {
    local source fichier dossier temporaire
    read -r -p "IP ou nom DNS du nœud source : " source || return 1
    read -r -p "Nom exact du fichier .vma.zst : " fichier || return 1

    if [[ ! "$source" =~ ^[a-zA-Z0-9][a-zA-Z0-9.-]*$ ||
          ! "$fichier" =~ ^vzdump-qemu-[0-9]+-[0-9_-]+\.vma\.zst$ ]]; then
        printf '%s\n' "Adresse IPv4 ou nom DNS, puis nom d’archive attendu."
        return 1
    fi

    dossier=/var/lib/vz/dump
    mkdir -p "$dossier" || return 1
    temporaire=$(mktemp "$dossier/.transfer.XXXXXXXX") || return 1
    if scp "root@$source:$dossier/$fichier" "$temporaire" &&
       ln -- "$temporaire" "$dossier/$fichier"; then
        rm -- "$temporaire"
        ls -lh -- "$dossier/$fichier"
    else
        rm -- "$temporaire"
        return 1
    fi
}
copier_archive_vm
```

Le nom définitif apparaît une fois la copie terminée. Une archive déjà présente avec ce nom est conservée.

## 4. Restaurer sur la cible

1. Ouvrir **Node cible -> local -> Backups**, sélectionner l’archive, puis cliquer sur **Restore**.

![Sélection d’une sauvegarde et bouton Restore](./assets/select-backup.jpg)

2. Dans **Restore VM**, sélectionner **Storage -> local-lvm** ou un autre stockage acceptant les disques de VM. Saisir un **VM ID** libre et laisser **Start after restore** décoché si l’option apparaît. Cliquer sur **Restore** et attendre **TASK OK**.

![Fenêtre Restore VM et paramètres de destination](./assets/restore.jpg)

Les captures illustrent les mêmes menus avec un stockage Synology. Cette procédure utilise **local** pour l’archive.

## 5. Vérifier la VM restaurée

Dans **VM -> Hardware**, vérifier le **Bridge**, le **VLAN Tag** et les périphériques avant de cliquer sur **Start**. Contrôler le démarrage dans **Console**, puis tester l’adresse IP et les services. Garder la VM source arrêtée pour éviter les conflits d’adresse IP ou de MAC.

Pour revenir à la source, arrêter d’abord la VM cible. Les modifications effectuées sur la cible depuis le transfert restent sur celle-ci.

[Documentation Proxmox Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html) · [Captures WunderTech](https://www.wundertech.net/how-to-backup-proxmox-to-a-synology-nas/)
