# Proxmox VE – P8 · Monter un partage NFS Synology

Ce lab utilise un dossier Synology dédié aux sauvegardes. Remplace les valeurs d’exemple par celles de ton réseau.

| Élément      | Exemple                    |
| ------------ | -------------------------- |
| NAS Synology | `192.168.10.50`            |
| Nœud Proxmox | `192.168.10.15`            |
| Dossier DSM  | `Proxmox-Backups`          |
| Export NFS   | `/volume1/Proxmox-Backups` |

## 1. Activer NFS dans DSM

Ouvre **Panneau de configuration -> Services de fichiers -> NFS**, active le service NFS et clique sur **Appliquer**. Le tuto utilise **NFSv3**.

![Activation du service NFS dans DSM](./assets/service-nfs.jpg)

## 2. Créer le dossier partagé Proxmox-Backups

1. Dans DSM, ouvre **Panneau de configuration -> Dossier partagé -> Créer -> Créer un dossier partagé**.

![Menu de création d’un dossier partagé dans DSM](./assets/dsm-creer-dossier.png)

2. Dans **Nom**, saisis exactement `Proxmox-Backups`. Dans **Emplacement**, choisis le volume de sauvegarde, par exemple **Volume 1**. Le nom `Test` visible sur la capture est celui utilisé par la source.

![Assistant DSM avec les champs Nom et Emplacement](./assets/dsm-nommer-dossier.png)

3. Clique sur **Suivant** jusqu’au récapitulatif, puis sur **Appliquer**. Valide l’écran des permissions s’il apparaît. Vérifie que **Proxmox-Backups** figure dans **Dossier partagé**.

## 3. Autoriser Proxmox sur le partage

Sélectionne **Proxmox-Backups**, puis ouvre **Modifier -> Autorisations NFS -> Créer**.

| Champ DSM        | Valeur                                                                                             |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| Nom d’hôte ou IP | IP du nœud Proxmox uniquement, par exemple `192.168.10.15`                                         |
| Privilège        | **Lecture/écriture**                                                                               |
| Squash           | **Mapper root sur admin**, pour permettre au processus de sauvegarde d’écrire sur ce partage dédié |
| Sécurité         | **sys**                                                                                            |

Enregistre et relève le **chemin de montage** affiché par DSM. NFS avec `sys` repose sur la confiance envers le client. Garde ce partage sur ton LAN de lab et, si le pare-feu DSM est actif, autorise le service NFS depuis l’IP du nœud.

![Règle NFS Synology pour l’adresse du nœud Proxmox](./assets/permissions-nfs.jpg)

## 4. Ajouter le stockage dans Proxmox

Ouvre **Datacenter -> Storage -> Add -> NFS**.

| Champ       | Valeur                                                         |
| ----------- | -------------------------------------------------------------- |
| ID          | `synology-nfs`                                                 |
| Server      | IP du NAS, par exemple `192.168.10.50`                         |
| Export      | Chemin indiqué par DSM, par exemple `/volume1/Proxmox-Backups` |
| Content     | **VZDump backup file**                                         |
| Nodes       | Le nœud autorisé dans DSM                                      |
| NFS Version | **3**, dans les options avancées si le champ est disponible    |

Clique sur **Add**. Proxmox monte le partage automatiquement. Les captures utilisent les valeurs d’un autre lab.

![Configuration du stockage NFS dans Proxmox](./assets/stockage-nfs.jpg)

## 5. Vérifier le montage et tester

Dans le **Shell** du nœud, vérifie que le stockage est actif et que le montage pointe vers le NAS.

```bash
pvesm status
findmnt --mountpoint /mnt/pve/synology-nfs
```

Ouvre **VM -> Backup -> Backup now**, choisis `synology-nfs` et lance la sauvegarde. Attends **TASK OK**, puis vérifie la présence de l’archive dans **Nœud -> synology-nfs -> Backups** ou dans le sous-dossier `dump` du partage Synology.

![Sélection du stockage Synology comme destination de sauvegarde](./assets/sauvegarde.jpg)

Si l’export n’apparaît pas, vérifie le service NFS, le pare-feu DSM et l’IP cliente autorisée. Si le montage fonctionne mais que la sauvegarde échoue, vérifie les droits d’écriture et l’espace libre du NAS.

[Autorisations NFS Synology](https://kb.synology.com/en-global/DSM/help/DSM/AdminCenter/file_share_privilege_nfs) · [Stockage NFS Proxmox](https://pve.proxmox.com/pve-docs/chapter-pvesm.html#storage_nfs) · [Captures WunderTech](https://www.wundertech.net/how-to-backup-proxmox-to-a-synology-nas/) · [Captures de création du dossier DSM – Marius Hosting](https://mariushosting.com/synology-how-to-create-a-shared-folder-on-dsm-7/)
