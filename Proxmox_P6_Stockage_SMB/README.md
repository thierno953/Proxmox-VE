# Proxmox VE – P6 · Ajouter un stockage SMB depuis Windows 10/11

Le partage Windows sert de destination pour les sauvegardes Proxmox. Il doit rester accessible pendant les sauvegardes. Pour sauvegarder une VM, utilise un PC Windows indépendant de cette VM.

| Exemple de lab     | Valeur               |
| ------------------ | -------------------- |
| IP du PC Windows   | `192.168.10.50`      |
| IP du nœud Proxmox | `192.168.10.15`      |
| Dossier Windows    | `C:\Proxmox-Backups` |
| Nom du partage     | `Proxmox-Backups`    |

## 1. Créer le partage sous Windows

Ouvre **Windows PowerShell en administrateur**. Sur un LAN de confiance, vérifie que le profil réseau Windows est **Privé** et adapte l’IP du nœud dans la dernière commande.

```powershell
$path = 'C:\Proxmox-Backups'
$user = 'pvebackup'
$account = "$env:COMPUTERNAME\$user"

New-LocalUser -Name $user -Password (Read-Host 'Mot de passe SMB' -AsSecureString)
New-Item -Path $path -ItemType Directory
icacls $path /grant "${account}:(OI)(CI)M"
New-SmbShare -Name 'Proxmox-Backups' -Path $path -ChangeAccess $account

New-NetFirewallRule -DisplayName 'SMB depuis Proxmox' -Direction Inbound `
  -Action Allow -Protocol TCP -LocalPort 445 -Profile Private `
  -RemoteAddress '192.168.10.15'

$env:COMPUTERNAME
```

Le compte dédié reçoit **Modification** sur le dossier NTFS et **Modification** sur le partage. Note le nom du PC affiché par la dernière commande.

## 2. Ajouter le stockage à Proxmox

Ouvre **Datacenter -> Storage -> Add -> SMB/CIFS**.

![Menu Add avec SMB/CIFS](./assets/ajouter-smb.png)

| Champ    | Valeur à saisir                                             |
| -------- | ----------------------------------------------------------- |
| ID       | `windows-smb`                                               |
| Server   | `192.168.10.50` ou l’IP de ton PC Windows                   |
| Username | `pvebackup`                                                 |
| Password | Mot de passe du compte Windows                              |
| Domain   | Nom du PC Windows affiché à l’étape 1, pour le compte local |
| Share    | `Proxmox-Backups`                                           |
| Content  | **VZDump backup file**                                      |
| Nodes    | Sélectionne le nœud concerné si tu as un cluster            |

Clique sur **Add**. Les captures montrent les valeurs d’un autre lab.

![Formulaire SMB/CIFS de Proxmox](./assets/configurer-smb.png)

## 3. Tester une sauvegarde

Ouvre **VM -> Backup -> Backup now**, choisis **windows-smb** et lance la sauvegarde. Attends **TASK OK**, puis vérifie que l’archive apparaît dans **Nœud -> windows-smb -> Backups** et dans le dossier `C:\Proxmox-Backups\dump` sous Windows.

![Stockage SMB/CIFS ajouté dans Proxmox](./assets/stockage-smb.png)

Si le partage ne s’affiche pas, vérifie l’IP, l’accès au port **TCP 445** et le compte Windows. Si le stockage apparaît mais que la sauvegarde échoue, vérifie les droits d’écriture SMB et NTFS ainsi que l’espace libre.

[Documentation Proxmox SMB/CIFS](https://pve.proxmox.com/pve-docs/chapter-pvesm.html#storage_cifs) · [Microsoft New-SmbShare](https://learn.microsoft.com/powershell/module/smbshare/new-smbshare) · [Captures RDR-IT](https://rdr-it.com/en/proxmox-add-an-smb-share/)
