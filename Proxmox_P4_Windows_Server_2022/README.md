# Proxmox VE – P4 · Installer Windows Server 2022

## 1. Importer les deux ISO

Télécharge l’[ISO Windows Server 2022](https://www.microsoft.com/fr-fr/evalcenter/evaluate-windows-server-2022) et l’[ISO VirtIO stable](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso). Importe-les dans **Nœud -> local -> ISO Images -> Upload**.

![Import de l’ISO Windows Server 2022 dans Proxmox](./assets/iso.jpg)

## 2. Créer la VM

Clique sur **Create VM** et utilise ces réglages de lab.

| Onglet  | Réglage                                                                                                                 |
| ------- | ----------------------------------------------------------------------------------------------------------------------- |
| General | `WS2022-01`                                                                                                             |
| OS      | ISO Windows Server 2022, type **Microsoft Windows**, profil **11/2022/2025** ou **11/2022** selon la version de Proxmox |
| System  | Machine **q35**, BIOS **OVMF (UEFI)**, disque EFI, contrôleur **VirtIO SCSI single**, **QEMU Agent** activé             |
| Disks   | Bus **SCSI**, disque virtuel de **64 Gio**                                                                              |
| CPU     | **1 socket, 2 cœurs**                                                                                                   |
| Memory  | **4096 MiB**                                                                                                            |
| Network | Bridge **vmbr0** si c’est ton LAN, modèle **VirtIO**                                                                    |

Après **Finish**, ouvre **VM -> Hardware -> Add -> CD/DVD Drive** et monte l’ISO **VirtIO** dans ce second lecteur. Démarre la VM, ouvre **Console** et appuie sur une touche si le démarrage depuis le CD est demandé.

![Ajout du second lecteur CD/DVD VirtIO](./assets/second-cd.jpg)

## 3. Installer Windows Server 2022

1. Choisis les paramètres régionaux et le clavier **Français (Belgique)** ou **Belge (point)**, selon le libellé de l’ISO.
2. Clique sur **Install now**. Sélectionne **Windows Server 2022 Standard Evaluation (Desktop Experience)** pour avoir le bureau graphique. Accepte la licence et choisis **Custom: Install Microsoft Server Operating System only**.

![Sélection de l’édition avec Desktop Experience](./assets/edition.jpg)

3. Si aucun disque ne s’affiche, clique sur **Load driver -> Browse**. Sur le CD **VirtIO**, ouvre `vioscsi\2k22\amd64`, sélectionne le pilote SCSI proposé, puis clique sur **Next**.

![Chargement du pilote du disque VirtIO SCSI](./assets/load-driver.jpg)

4. Sélectionne l’espace non alloué du disque virtuel de **64 Gio**, puis clique sur **Next**. Au redémarrage, laisse la VM démarrer sur son disque. Définis le mot de passe **Administrator** et connecte-toi.

![Disque virtuel visible après le chargement du pilote](./assets/disk.jpg)

## 4. Installer VirtIO et mettre à jour

1. Dans l’Explorateur, ouvre le CD VirtIO et exécute **virtio-win-guest-tools.exe** en administrateur. Installe les pilotes et l’agent QEMU, puis redémarre la VM.
2. Vérifie le réseau avec `ipconfig`. Si le pilote réseau manque, installe-le depuis `NetKVM\2k22\amd64` sur le CD VirtIO.
3. Lance **Windows Update**. Vérifie que le résumé de la VM dans Proxmox affiche son adresse IP, puis éjecte les deux ISO dans **Hardware**.

![Lancement de l’installation des outils VirtIO](./assets/tools.jpg)

[Guide Proxmox pour Windows Server 2022](https://pve.proxmox.com/wiki/Windows_2022_guest_best_practices) · [Captures d’Anthony Constant](https://anthonyconstant.co.uk/blog/f/installing-windows-server-2022-vm-in-proxmox-ve)
