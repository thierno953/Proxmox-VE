# Proxmox VE – P5 · Installer Windows 11

## 1. Importer les ISO

Télécharge l’[ISO Windows 11 x64](https://www.microsoft.com/fr-fr/software-download/windows11) et l’[ISO VirtIO stable](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso). Dans Proxmox, ouvre **Nœud -> local -> ISO Images -> Upload** et importe les deux fichiers.

![ISO Windows et VirtIO importées dans Proxmox](./assets/iso.png)

## 2. Créer la VM

Clique sur **Create VM** et utilise ces réglages pour le lab.

| Onglet  | Réglage                                                                                                                                                                    |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| General | `WIN11`                                                                                                                                                                    |
| OS      | ISO Windows 11, type **Microsoft Windows**, profil incluant **11**                                                                                                         |
| System  | Machine **q35**, BIOS **OVMF (UEFI)**, **Add EFI Disk** avec **Pre-Enroll keys**, **Add TPM** en version **2.0**, contrôleur **VirtIO SCSI single**, **QEMU Agent** activé |
| Disks   | Bus **SCSI**, disque virtuel de **80 Gio**                                                                                                                                 |
| CPU     | **1 socket, 2 cœurs**, type **host** pour ce lab sur un seul hôte compatible Windows 11                                                                                    |
| Memory  | **8192 MiB**                                                                                                                                                               |
| Network | Bridge **vmbr0** si c’est ton LAN, modèle **VirtIO**                                                                                                                       |

![Réglages UEFI, EFI, TPM 2.0 et VirtIO SCSI dans Proxmox](./assets/system.png)

Après **Finish**, ouvre **VM -> Hardware -> Add -> CD/DVD Drive** et monte l’ISO **VirtIO** dans ce second lecteur. Si ton assistant propose d’ajouter directement le lecteur VirtIO, tu peux le faire à l’étape **OS**.

![Ajout du lecteur CD/DVD VirtIO](./assets/cd-virtio.png)

## 3. Installer Windows 11 et charger les pilotes

1. Démarre la VM, ouvre **Console** et appuie sur une touche si le démarrage depuis le CD est demandé.
2. Choisis l’installation de **Windows 11 Pro** si elle est proposée et que tu as la licence correspondante. Sélectionne **Belgique** pour la région et **Belge (point)** pour le clavier AZERTY belge.
3. À l’écran des disques, clique sur **Load driver -> Browse**. Sur le CD VirtIO, ouvre `vioscsi\w11\amd64` et charge le pilote **Red Hat VirtIO SCSI**.
4. Sur le même écran, utilise à nouveau **Load driver** et sélectionne `NetKVM\w11\amd64` pour préparer le réseau. Sélectionne l’espace non alloué du disque de **80 Gio** et lance l’installation.

![Disque virtuel visible après chargement du pilote SCSI. La capacité affichée est celle du lab de la capture.](./assets/disque.png)

5. Au redémarrage, laisse la VM démarrer sur son disque. Termine la configuration de Windows. Si le réseau est absent à cette étape, utilise **Install driver** si le bouton apparaît et pointe vers `NetKVM\w11\amd64` sur le CD VirtIO.

## 4. Installer les outils et vérifier

Dans Windows, ouvre le CD VirtIO et lance **virtio-win-guest-tools.exe**. Installe les pilotes et l’agent QEMU, puis redémarre.

![Installation des pilotes VirtIO et de l’agent QEMU](./assets/outils.png)

- Lance **Windows Update**.
- Vérifie **TPM 2.0** avec `tpm.msc` et **Démarrage sécurisé activé** avec `msinfo32`.
- Vérifie le réseau avec `ipconfig` et l’adresse IP dans **VM -> Summary**.
- Éjecte les deux ISO depuis **Hardware**.

[Configuration requise de Windows 11](https://www.microsoft.com/fr-fr/windows/windows-11-specifications) · [Captures de WunderTech](https://www.wundertech.net/how-to-install-windows-11-on-proxmox/)
