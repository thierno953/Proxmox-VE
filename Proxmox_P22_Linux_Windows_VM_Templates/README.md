# Proxmox VE 9 – P22 · Clones and VM Templates

Créer des modèles réutilisables pour **Ubuntu Server 24.04 LTS**, **Rocky Linux 9**, **Windows Server 2022** et **Windows 11 Pro**. Les exemples utilisent `vmbr0` avec DHCP et `local-lvm` pour les disques. Adapter ces valeurs si le lab utilise un autre bridge ou stockage.

| Type de clone    | Usage                                                                                        |
| ---------------- | -------------------------------------------------------------------------------------------- |
| **Full Clone**   | Copie indépendante du disque. Utilisée dans les exercices ci-dessous.                        |
| **Linked Clone** | Création rapide sur un stockage compatible. Le clone dépend des disques de base du template. |

## 1. Linux · Créer un template Cloud-Init

Dans **Node -> Shell**, vérifier les VM ID, le stockage et le bridge.

```bash
qm list
pvesm status
ip -br link show vmbr0
```

Utiliser le bloc suivant pour créer un template. À l’invite, saisir `ubuntu` ou `rocky`. Le bloc utilise l’ID `9000` pour Ubuntu et `9001` pour Rocky. Vérifier que l’ID correspondant est libre sur le cluster avant de continuer.

```bash
creer_template_linux() {
    local choix id nom url image
    read -r -p "Distribution (ubuntu ou rocky) : " choix || return 1
    case "$choix" in
        ubuntu)
            id=9000
            nom=ubuntu-2404-template
            url=https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
            ;;
        rocky)
            id=9001
            nom=rocky-9-template
            url=https://dl.rockylinux.org/pub/rocky/9/images/x86_64/Rocky-9-GenericCloud-Base.latest.x86_64.qcow2
            ;;
        *)
            printf '%s\n' "Saisir ubuntu ou rocky."
            return 1
            ;;
    esac
    image="/var/tmp/${url##*/}"
    curl --fail --location --output "$image" "$url" &&
    qm create "$id" --name "$nom" --memory 2048 --cores 2 --ostype l26 \
      --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci &&
    qm set "$id" --scsi0 "local-lvm:0,import-from=$image" &&
    qm set "$id" --ide2 local-lvm:cloudinit --boot order=scsi0 \
      --serial0 socket --vga serial0 &&
    qm template "$id"
}
creer_template_linux
```

Le template démarre pour la première fois par l’intermédiaire d’un clone. En cas d’erreur après la création de la VM, consulter **Tasks** et `qm config ID` pour reprendre l’étape en échec.

## 2. Linux · Cloner et tester

Exécuter le bloc ci-dessous dans **Node -> Shell**. Il crée le clone avec DHCP et le compte correspondant à l’image.

```bash
cloner_linux() {
    local choix source id nom utilisateur
    read -r -p "Distribution (ubuntu ou rocky) : " choix || return 1
    case "$choix" in
        ubuntu) source=9000; id=220; nom=ubuntu-lab; utilisateur=ubuntu ;;
        rocky)  source=9001; id=221; nom=rocky-lab; utilisateur=rocky ;;
        *) printf '%s\n' "Saisir ubuntu ou rocky."; return 1 ;;
    esac
    qm clone "$source" "$id" --name "$nom" --full 1 --storage local-lvm &&
    qm set "$id" --ciuser "$utilisateur" --ipconfig0 ip=dhcp
}
cloner_linux
```

Dans **VM -> Cloud-Init -> SSH public key -> Edit**, ajouter la **clé publique** du poste d’administration. Pour créer une clé dédiée depuis **PowerShell** ou un terminal avec OpenSSH, exécuter `ssh-keygen -t ed25519 -C "proxmox-p22"` et conserver la clé privée sur ce poste. Copier le contenu du fichier `.pub`.

![Onglet Cloud-Init de Proxmox VE](./assets/cloud-init.png)

Cliquer sur **Regenerate Image**, puis **Start**. Relever l’IP dans les baux DHCP du réseau. Depuis le poste d’administration, lancer `ssh ubuntu@IP_DE_LA_VM` ou `ssh rocky@IP_DE_LA_VM` en remplaçant l’adresse. Si la clé a été enregistrée sous un nom personnalisé, ajouter `-i` suivi du chemin de la clé privée. Dans la VM, vérifier le résultat.

```bash
cloud-init status --wait
hostname
ip -br addr
lsblk
```

Si le disque du clone doit être agrandi, le faire de préférence avant son premier démarrage, par exemple `qm resize 220 scsi0 +20G` pour le clone Ubuntu. Vérifier ensuite les tailles de la partition et du système de fichiers dans la VM.

## 3. Windows · Préparer la VM de référence

Créer une VM de référence dédiée avec **Windows Server 2022 Desktop Experience** (P4) ou **Windows 11 Pro** (P5). Installer Windows Update, les pilotes **VirtIO** et **QEMU Guest Agent**. Pour Windows 11, conserver **OVMF**, le disque **EFI** et le **TPM 2.0**.

Utiliser une VM en groupe de travail avant la jonction au domaine. Garder les contrôleurs de domaine et les serveurs déjà configurés en dehors de ce modèle. Vérifier que le disque système est déchiffré si BitLocker ou **Device Encryption** a été activé. Retirer les ISO dans **Hardware** et sauvegarder la VM de référence avant de la généraliser.

Dans **PowerShell en administrateur**, lancer Sysprep.

```powershell
& "$env:WINDIR\System32\Sysprep\Sysprep.exe" /generalize /oobe /shutdown
```

Attendre l’arrêt complet. Si Sysprep échoue, consulter `C:\Windows\System32\Sysprep\Panther\setuperr.log`. Après un arrêt réussi, laisser la VM source éteinte pour conserver l’état préparé. Dans Proxmox, cliquer droit sur la VM, puis **Convert to Template**.

## 4. Windows · Créer le clone et vérifier

1. Cliquer droit sur le template -> **Clone**. Sélectionner **Mode -> Full Clone**, un **VM ID** libre et le stockage cible. Exemple de nom : `WS2022-LAB01` ou `WIN11-LAB01`.
2. Cliquer sur **Start**, ouvrir **Console** et terminer la configuration Windows. Donner un nom unique au clone et vérifier son réseau. Joindre le domaine après cette étape si nécessaire.
3. Vérifier que les pilotes et l’agent QEMU sont présents. Pour Windows 11, contrôler le TPM et Secure Boot avec `tpm.msc` et `msinfo32`.

![Fenêtre de création d’un Full Clone](./assets/full-clone.png)

Dans **PowerShell** sur le clone, vérifier le nom et l’adresse obtenue.

```powershell
hostname
ipconfig
Get-Service -Name 'QEMU-GA'
```

[Guide d’origine du dépôt PFSENSE](https://github.com/thierno953/PFSENSE/tree/main/Proxmox%20PVE/04-Clones%20and%20VM%20Templates) · [Cloud-Init Proxmox](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_cloud_init) · [Microsoft Sysprep](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/sysprep-command-line-options) · [Captures officielles Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
