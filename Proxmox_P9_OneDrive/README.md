# Proxmox VE – P9 · Monter OneDrive avec rclone

Tu vas connecter OneDrive, afficher ses fichiers dans Proxmox et copier une sauvegarde de VM. Suis les étapes dans l’ordre et colle chaque bloc dans le terminal indiqué.

## 1. Installer rclone sur Proxmox

Dans l’interface web, sélectionne **ton nœud Proxmox → Shell**. La session s’ouvre en root.

```bash
apt update && apt install -y rclone fuse3
```

Puis lance l’assistant.

```bash
rclone config
```

## 2. Créer la connexion OneDrive

Entre **une réponse à la fois**, puis appuie sur **Entrée**. Le texte des questions peut varier selon la version.

| Si rclone te demande…                          | Fais ceci                                                             |
| ---------------------------------------------- | --------------------------------------------------------------------- |
| New remote                                     | Tape `n`                                                              |
| name                                           | Tape `onedrive`                                                       |
| Storage                                        | Tape `onedrive` ou le numéro affiché à côté de **Microsoft OneDrive** |
| client_id                                      | Appuie sur **Entrée**                                                 |
| client_secret                                  | Appuie sur **Entrée**                                                 |
| region                                         | Appuie sur **Entrée** pour le cloud Microsoft global                  |
| Edit advanced config?                          | Tape `n`                                                              |
| Use web browser to automatically authenticate? | Tape `n`                                                              |

![Création d’une connexion dans rclone config](./assets/remote.png)

![Champ du nom de la connexion](./assets/nom.png)

Laisse le Shell Proxmox ouvert à l’invite **config_token>**.

## 3. Autoriser rclone depuis ton PC Windows

Sur **ton PC Windows**, ouvre **PowerShell**. Si rclone n’est pas installé, colle cette commande.

```powershell
winget install --id Rclone.Rclone --exact
```

Ferme puis rouvre PowerShell. Retourne dans le **Shell Proxmox**, copie la commande affichée qui commence par `rclone authorize "onedrive"`, puis colle **cette ligne entière dans PowerShell sur Windows**. Elle peut contenir un argument supplémentaire.

Connecte-toi à Microsoft dans le navigateur. Copie le jeton que rclone affiche dans PowerShell et colle-le dans **config_token> sur Proxmox**. Garde ce jeton privé.

Dans **Proxmox**, choisis **OneDrive Personal or Business**, sélectionne le bon lecteur, valide la connexion, puis tape `q` pour quitter l’assistant.

## 4. Créer le dossier et monter OneDrive

De retour dans le **Shell Proxmox**, colle ce bloc.

```bash
rclone lsd onedrive: &&
rclone mkdir onedrive:Proxmox-Backups &&
mkdir -p /mnt/onedrive
```

Si le bloc se termine sans erreur, lance le montage.

```bash
rclone mount onedrive:Proxmox-Backups /mnt/onedrive --read-only
```

Laisse ce Shell ouvert. Le montage peut rester silencieux. Ouvre un **second Shell Proxmox** depuis un autre onglet et vérifie le montage.

```bash
findmnt --mountpoint /mnt/onedrive && ls -lah /mnt/onedrive
```

Le dossier peut être vide au début. Pour démonter, fais **Ctrl+C** dans le premier Shell. Le montage est temporaire et sert à consulter les fichiers.

## 5. Créer et copier une sauvegarde

Dans Proxmox, ouvre **VM → Backup → Backup now**, choisis le stockage **local**, puis lance la sauvegarde. Attends **TASK OK**. Les commandes ci-dessous utilisent le chemin par défaut du stockage `local`.

Dans le **second Shell Proxmox**, liste les archives.

```bash
ls -lh /var/lib/vz/dump/
```

Repère le nom de ton fichier `vzdump-qemu-…vma.zst`. Colle **tout le bloc suivant**. Quand le Shell te demande le nom, colle uniquement le nom du fichier et appuie sur **Entrée**.

```bash
copier_sauvegarde_onedrive() {
    local nom archive
    read -r -p "Nom exact du fichier de sauvegarde : " nom || return 1
    archive="/var/lib/vz/dump/${nom}"
    if [[ -z "$nom" || "$nom" == */* || ! -f "$archive" ]]; then
        printf '%s\n' "Fichier introuvable. Vérifie le nom dans la liste."
        return 1
    fi
    rclone copyto "$archive" "onedrive:Proxmox-Backups/$nom" --progress &&
    rclone lsjson --stat "onedrive:Proxmox-Backups/$nom"
}
copier_sauvegarde_onedrive
```

Si la copie réussit, le dernier résultat affiche le **nom et la taille du fichier distant**. Tu peux aussi le retrouver dans **OneDrive → Proxmox-Backups**.

Pour restaurer, télécharge l’archive depuis OneDrive vers le dossier de sauvegarde de Proxmox, puis ouvre **Nœud → local → Backups**, sélectionne l’archive et clique sur **Restore**.

[rclone OneDrive](https://rclone.org/onedrive/) · [Autorisation depuis un autre PC](https://rclone.org/remote_setup/) · [Montage rclone](https://rclone.org/commands/rclone_mount/) · [Captures It's FOSS](https://itsfoss.com/use-onedrive-linux-rclone/)
