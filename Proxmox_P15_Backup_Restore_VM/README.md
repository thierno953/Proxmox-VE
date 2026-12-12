# Proxmox VE – P15 · Backup and Restore Virtual Machines

Sauvegarde d’une VM QEMU avec VZDump, puis restauration sous un **nouvel ID** pour vérifier que la VM et ses données sont récupérables.

| Paramètre                      | Exemple de lab                                           |
| ------------------------------ | -------------------------------------------------------- |
| VM source                      | `100`                                                    |
| Destination de sauvegarde      | `synology-nfs` du P8, avec **VZDump backup file** activé |
| VM restaurée                   | `9100`, à condition que cet ID soit libre                |
| Stockage des disques restaurés | `local-lvm`, avec assez d’espace libre                   |

## 1. Créer une sauvegarde

Pour contrôler les données après restauration, créer un fichier témoin avant la sauvegarde. Exemple à exécuter **dans la VM Linux**.

```bash
printf '%s\n' 'Proxmox P15 - Restore test' > "$HOME/p15-restore-test.txt"
sha256sum "$HOME/p15-restore-test.txt"
```

Noter le SHA-256 obtenu.

1. Dans Proxmox, ouvrir **VM -> Backup -> Backup now**.
2. Choisir **Storage -> synology-nfs**, **Mode -> Snapshot** et **Compression -> ZSTD**. Le mode **Snapshot** permet de sauvegarder une VM en cours d’exécution. Pour un test à froid, arrêter d’abord la VM et choisir **Stop**.
3. Cliquer sur **Backup** et attendre **TASK OK**. Consulter le journal pour vérifier que les disques attendus ont été inclus.

![Onglet Backup de la VM et bouton Backup now](./assets/backup.jpg)

## 2. Restaurer sous un nouvel ID

Ouvrir **Node -> synology-nfs -> Backups**, sélectionner l’archive de la VM `100`, puis cliquer sur **Restore**.

![Sélection de l’archive dans Backups](./assets/select-backup.jpg)

Dans la fenêtre de restauration, renseigner **VM ID -> 9100** et **Storage -> local-lvm**. Si les options sont affichées, cocher **Unique** pour générer de nouvelles adresses MAC et laisser **Start after restore** décoché. Lancer **Restore** et attendre **TASK OK**.

![Fenêtre de restauration avec les champs Storage et VM ID](./assets/restore.jpg)

Les captures illustrent les menus avec les valeurs d’un autre lab.

## 3. Valider la restauration

1. Avant **Start**, ouvrir **VM 9100 -> Hardware -> Network Device -> Edit** et cocher **Disconnect**, ou utiliser un bridge de test isolé. Une nouvelle adresse MAC ne change pas l’IP statique configurée dans l’OS.
2. Démarrer la VM restaurée, puis ouvrir **Console**. Vérifier le démarrage et le fichier témoin. Dans la VM Linux restaurée, exécuter avec le même compte.

```bash
sha256sum "$HOME/p15-restore-test.txt"
```

3. Comparer le résultat à celui relevé avant la sauvegarde. Pour valider les services réseau, utiliser le réseau de test isolé.

La restauration est validée lorsque la VM démarre et que le fichier témoin présente le même SHA-256.

## 4. Planifier les sauvegardes

Ouvrir **Datacenter -> Backup -> Add**. Sélectionner le **Node**, le **Storage**, la **Schedule** et les VM à sauvegarder. Dans **Retention**, définir par exemple **Keep Last -> 7**. Enregistrer et vérifier le résultat de la première exécution dans **Tasks**.

![Paramètres généraux d’une tâche de sauvegarde planifiée](./assets/backup-job.png)

[Documentation Proxmox Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html) · [Captures Backup et Restore – WunderTech](https://www.wundertech.net/how-to-backup-proxmox-to-a-synology-nas/) · [Capture de la planification – Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
