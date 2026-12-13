# Proxmox VE Lab · P01–P29

Série de guides en français pour installer, administrer et dépanner Proxmox VE. Les libellés de l’interface restent en anglais.

## Parcours conseillé

- **Premier nœud** - P01 à P05 pour installer Proxmox et créer les VM. En virtualisation imbriquée, monter directement l’ISO pour le P02.
- **Réseau et sauvegarde** - P20, lab pfSense, P21, puis P15 pour vérifier une restauration.
- **Cluster et résilience** - P12 avant P13 et P26. Le P27 établit le lab Ceph à trois nœuds utilisé dans P28 et P29.

## Index des guides

### Installation et machines virtuelles

| Chapitre | Guide                                                                |
| -------- | -------------------------------------------------------------------- |
| P01      | [Créer la clé USB](./P01-USB/README.md)                              |
| P02      | [Installer Proxmox VE](./P02-Installation/README.md)                 |
| P03      | [Installer Ubuntu Server 22.04](./P03-Ubuntu-Server-22-04/README.md) |
| P04      | [Installer Windows Server 2022](./P04-Windows-Server-2022/README.md) |
| P05      | [Installer Windows 11](./P05-Windows-11/README.md)                   |

### Stockage et administration

| Chapitre | Guide                                                                            |
| -------- | -------------------------------------------------------------------------------- |
| P06      | [Ajouter un partage SMB Windows](./P06-Stockage-SMB/README.md)                   |
| P07      | [Ajouter un disque interne ou USB](./P07-Disque-Physique-USB/README.md)          |
| P08      | [Monter un partage NFS Synology](./P08-NFS-Synology/README.md)                   |
| P09      | [Monter OneDrive avec rclone](./P09-OneDrive/README.md)                          |
| P10      | [Transférer une VM entre nœuds sans cluster](./P10-Move-VM-No-Cluster/README.md) |
| P11      | [Changer l’IP de gestion du nœud](./P11-Change-Host-IP/README.md)                |

### Cluster, sauvegarde et RAID

| Chapitre | Guide                                                                                 |
| -------- | ------------------------------------------------------------------------------------- |
| P12      | [Créer un cluster et migrer une VM](./P12-Cluster-VM-Migration/README.md)             |
| P13      | [Tester la HA avec NAS et QDevice](./P13-HA-NAS-Failover/README.md)                   |
| P14      | [Retirer un nœud du cluster](./P14-Remove-Cluster-Node/README.md)                     |
| P15      | [Sauvegarder et restaurer une VM](./P15-Backup-Restore-VM/README.md)                  |
| P16      | [Configurer les notifications e-mail](./P16-Backup-Email-Notifications/README.md)     |
| P17      | [Créer un miroir ZFS et remplacer un disque](./P17-ZFS-Mirror-Replace-Disk/README.md) |
| P18      | [Créer un RAID 1 mdadm et remplacer un disque](./P18-mdadm-RAID1/README.md)           |
| P19      | [Agrandir local et local-lvm](./P19-Resize-Local-LVM/README.md)                       |

### Réseau et exploitation des VM

| Chapitre | Guide                                                                                      |
| -------- | ------------------------------------------------------------------------------------------ |
| P20      | [Configurer les bridges et VLAN](./P20-Networking/README.md)                               |
| P21      | [Durcir l’hôte Proxmox](./P21-Hardening/README.md)                                         |
| P22      | [Créer des templates Linux et Windows](./P22-Linux-Windows-VM-Templates/README.md)         |
| P23      | [Agrandir le disque d’une VM](./P23-Resize-VM-Disk/README.md)                              |
| P24      | [Planifier le démarrage et l’arrêt d’une VM](./P24-Schedule-VM-Startup-Shutdown/README.md) |
| P25      | [Attribuer un disque physique à une VM](./P25-Physical-Disk-Passthrough/README.md)         |

### Réplication et Ceph

| Chapitre | Guide                                                                   |
| -------- | ----------------------------------------------------------------------- |
| P26      | [Tester la HA avec réplication ZFS](./P26-HA-ZFS-Replication/README.md) |
| P27      | [Tester la HA avec Ceph](./P27-Ceph-HA-Failover/README.md)              |
| P28      | [Remplacer un nœud Ceph](./P28-Ceph-Replace-Failed-Node/README.md)      |
| P29      | [Remplacer un disque Ceph](./P29-Ceph-Replace-Failed-Disk/README.md)    |

## validation

**Windows PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\p15-restore-test.txt"
```

**Linux**

```bash
sha256sum "$HOME/p15-restore-test.txt"
```
