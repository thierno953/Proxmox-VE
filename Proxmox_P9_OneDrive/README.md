# Proxmox VE - P9 · Mount OneDrive as Cloud Storage

Configuration de Microsoft OneDrive avec rclone sur Proxmox VE. Le montage temporaire en lecture seule permet de consulter les fichiers. Les sauvegardes de VM terminées sont transférées vers OneDrive avec `rclone copyto`.

## 1. Installer rclone sur Proxmox

Dans l’interface web de Proxmox VE, ouvrir **Node -> Shell**. La session s’ouvre avec le compte `root`.

```bash
apt update && apt install -y rclone fuse3
```

Lancer l’assistant de configuration.

```bash
rclone config
```

## 2. Créer la connexion OneDrive

Saisir une réponse à la fois, puis valider avec **Entrée**. Les invites peuvent varier selon la version de rclone.

| Invite rclone                                  | Réponse                                                                 |
| ---------------------------------------------- | ----------------------------------------------------------------------- |
| New remote                                     | Saisir `n`                                                              |
| name                                           | Saisir `onedrive`                                                       |
| Storage                                        | Saisir `onedrive` ou le numéro affiché à côté de **Microsoft OneDrive** |
| client_id                                      | Appuyer sur **Entrée**                                                  |
| client_secret                                  | Appuyer sur **Entrée**                                                  |
| region                                         | Appuyer sur **Entrée** pour le cloud Microsoft global                   |
| Edit advanced config?                          | Saisir `n`                                                              |
| Use web browser to automatically authenticate? | Saisir `n`                                                              |

![Création d’une connexion dans rclone config](./assets/remote.png)

![Champ du nom de la connexion](./assets/nom.png)

Laisser le **Shell** Proxmox ouvert à l’invite **config_token>**.

## 3. Autoriser rclone depuis un PC Windows

Sur le **PC Windows**, ouvrir **PowerShell**. Si rclone est absent, exécuter la commande suivante.

```powershell
winget install --id Rclone.Rclone --exact
```

Fermer puis rouvrir **PowerShell**. Copier depuis le **Shell** Proxmox la ligne complète qui commence par `rclone authorize "onedrive"`, puis l’exécuter dans **PowerShell**. Conserver les éventuels arguments affichés par l’assistant.

Se connecter à Microsoft dans le navigateur. Copier le jeton OAuth affiché dans **PowerShell**, puis le coller à l’invite `config_token>` dans le **Shell** Proxmox. Conserver ce jeton privé.

Dans le **Shell** Proxmox, sélectionner **OneDrive Personal or Business**, choisir le lecteur OneDrive, confirmer, puis saisir `q` pour quitter.

## 4. Créer le dossier et monter OneDrive

Exécuter le bloc suivant dans le **Shell** Proxmox.

```bash
rclone lsd onedrive: &&
rclone mkdir onedrive:Proxmox-Backups &&
mkdir -p /mnt/onedrive
```

Si les commandes se terminent sans erreur, lancer le montage.

```bash
rclone mount onedrive:Proxmox-Backups /mnt/onedrive --read-only
```

Laisser le premier **Shell** ouvert. Dans un second onglet Proxmox, ouvrir **Node -> Shell** et vérifier le montage.

```bash
findmnt --mountpoint /mnt/onedrive && ls -lah /mnt/onedrive
```

Le dossier peut être vide au début. Pour démonter le dossier, utiliser **Ctrl+C** dans le premier Shell. Le montage est temporaire et sert à consulter les fichiers.

## 5. Créer et copier une sauvegarde

Dans Proxmox, ouvrir **VM -> Backup -> Backup now**. Sélectionner **local** dans **Storage**, lancer la sauvegarde et attendre **TASK OK**. Les commandes ci-dessous utilisent le chemin par défaut du stockage `local`.

Dans le **second Shell Proxmox**, lister les archives.

```bash
ls -lh /var/lib/vz/dump/
```

Repérer le nom de l’archive, par exemple `vzdump-qemu-…vma.zst`. Copier-coller le bloc complet dans le **Shell**. À l’invite, saisir uniquement le nom du fichier, puis valider.

```bash
copier_sauvegarde_onedrive() {
    local nom archive
    read -r -p "Nom exact du fichier de sauvegarde : " nom || return 1
    archive="/var/lib/vz/dump/${nom}"
    if [[ -z "$nom" || "$nom" == */* || ! -f "$archive" ]]; then
        printf '%s\n' "Fichier introuvable. Vérifier le nom dans la liste."
        return 1
    fi
    rclone copyto "$archive" "onedrive:Proxmox-Backups/$nom" --progress &&
    rclone lsjson --stat "onedrive:Proxmox-Backups/$nom"
}
copier_sauvegarde_onedrive
```

Si la copie réussit, le dernier résultat affiche le **nom et la taille du fichier distant**. Le fichier apparaît également dans **OneDrive -> Proxmox-Backups**.

Pour restaurer une VM, rapatrier l’archive vers le dossier de sauvegarde de Proxmox. Ouvrir **Node -> local -> Backups**, sélectionner l’archive, puis cliquer sur **Restore**.

[rclone OneDrive](https://rclone.org/onedrive/) · [Autorisation depuis un autre PC](https://rclone.org/remote_setup/) · [Montage rclone](https://rclone.org/commands/rclone_mount/) · [Captures It's FOSS](https://itsfoss.com/use-onedrive-linux-rclone/)
