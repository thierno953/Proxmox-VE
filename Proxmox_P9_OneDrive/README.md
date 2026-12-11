# Proxmox VE – P9 · Monter OneDrive avec rclone

Monte OneDrive en lecture seule pour consulter les fichiers depuis le nœud. Pour les sauvegardes, lance VZDump sur un stockage Proxmox, puis copie l’archive terminée vers OneDrive.

## 1. Connecter OneDrive

Dans le **Shell** du nœud Proxmox, en root.

```bash
apt update
apt install rclone fuse3
rclone config
```

1. Tape **n**, nomme la connexion `onedrive`, puis choisis **Microsoft OneDrive**. Saisis `onedrive` comme type si l’assistant l’accepte. Les numéros du menu peuvent varier.
2. Laisse **Client ID** et **Client Secret** vides pour utiliser la configuration par défaut, puis réponds **n** à la configuration avancée. Pour l’authentification par navigateur, réponds **n** si le nœud n’a pas de navigateur.
3. Sur ton PC équipé de rclone, exécute **la commande exacte affichée sur le nœud**, qui commence par `rclone authorize "onedrive"`. Connecte-toi à Microsoft dans le navigateur. Colle le jeton obtenu uniquement dans l’invite `config_token` du nœud. Garde le jeton et le fichier de configuration privés.
4. Choisis **OneDrive Personal or Business**, sélectionne le bon lecteur, valide et quitte avec **q**.

![Menu rclone config et option de création d’une connexion](./assets/remote.png)

![Champ du nom de la connexion dans rclone config](./assets/nom.png)

## 2. Monter OneDrive

```bash
rclone lsd onedrive:
rclone mkdir onedrive:Proxmox-Backups
mkdir -p /mnt/onedrive
rclone mount onedrive:Proxmox-Backups /mnt/onedrive --read-only
```

Laisse ce terminal ouvert. Dans un second **Shell** sur le même nœud, vérifie le montage.

```bash
findmnt --mountpoint /mnt/onedrive
ls -lah /mnt/onedrive
```

Pour démonter OneDrive, fais **Ctrl+C** dans le terminal qui exécute le montage. Le montage de ce tuto est temporaire.

## 3. Copier une sauvegarde terminée

Dans Proxmox, ouvre **VM → Backup → Backup now**, choisis le stockage **local** s’il accepte les sauvegardes, puis attends **TASK OK**.

Sur le nœud, liste les archives et adapte le nom du fichier à celui de ta sauvegarde.

```bash
ls -lh /var/lib/vz/dump/
archive='/var/lib/vz/dump/vzdump-qemu-100-EXEMPLE.vma.zst'
rclone copyto "$archive" "onedrive:Proxmox-Backups/${archive##*/}" --progress
```

Vérifie que la commande se termine sans erreur et que le fichier apparaît dans **OneDrive → Proxmox-Backups**. Pour restaurer, rapatrie l’archive vers un stockage Proxmox qui accepte les sauvegardes, puis ouvre son onglet **Backups → Restore**.

[rclone OneDrive](https://rclone.org/onedrive/) · [Authentification sans navigateur local](https://rclone.org/remote_setup/) · [Montage rclone](https://rclone.org/commands/rclone_mount/) · [Captures de l’assistant rclone, It's FOSS](https://itsfoss.com/use-onedrive-linux-rclone/)
