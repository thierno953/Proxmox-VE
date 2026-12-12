# Proxmox VE – P3 · Installer Ubuntu Server 22.04 LTS

## 1. Importer l’ISO

Télécharge [Ubuntu Server 22.04 LTS (amd64)](https://releases.ubuntu.com/22.04/). Dans Proxmox, ouvre **Nœud -> local -> ISO Images -> Upload** et sélectionne l’ISO `ubuntu-22.04.*-live-server-amd64.iso`.

## 2. Créer la VM

Clique sur **Create VM** et utilise ces valeurs pour le lab.

| Onglet  | Paramètre                                                                    |
| ------- | ---------------------------------------------------------------------------- |
| General | Nom `ubuntu2204`                                                             |
| OS      | ISO Ubuntu Server importée                                                   |
| System  | Options par défaut                                                           |
| Disks   | 32 Go sur un stockage qui accepte les disques de VM, par exemple `local-lvm` |
| CPU     | 1 socket, 2 cœurs                                                            |
| Memory  | 4096 MiB                                                                     |
| Network | Bridge `vmbr0`, modèle **VirtIO**                                            |

![Onglet OS de l’assistant Proxmox, emplacement du choix de l’ISO](./assets/gui-create-vm-os.png)

Vérifie le récapitulatif, clique sur **Finish**, démarre la VM et ouvre **Console**.

## 3. Installer Ubuntu Server

1. Choisis **Try or Install Ubuntu Server**. Sélectionne la langue, puis **Belgian** et la variante **Belgian** pour un clavier AZERTY belge. Teste la saisie.
2. Choisis **Ubuntu Server**. Garde le DHCP si la VM reçoit une adresse. Laisse le proxy vide si ton réseau n’en utilise pas et conserve le miroir proposé.
3. Choisis **Use an entire disk**, vérifie que le disque virtuel de **32 Go** est sélectionné et confirme son effacement.

![Sélection du disque virtuel dans l’installateur Ubuntu](./assets/Ubuntu-Server-Storage.png)

4. Crée ton compte administrateur et mets `ubuntu2204` comme nom de serveur. À l’écran SSH, coche **Install OpenSSH server** si tu veux administrer la VM à distance. Tu peux passer les écrans Ubuntu Pro et snaps.

![Option d’installation d’OpenSSH Server](./assets/Ubuntu-Server-SSH.png)

5. À la fin, clique sur **Reboot Now**. Si l’installateur demande de retirer le média, ouvre **VM -> Hardware -> CD/DVD Drive -> Edit**, sélectionne **Do not use any media**, puis appuie sur **Entrée** dans la console.

![Fin de l’installation et bouton Reboot Now](./assets/Ubuntu-Server-Installation-Finishes.png)

## 4. Mettre à jour et vérifier

Connecte-toi avec le compte créé pendant l’installation.

```bash
sudo timedatectl set-timezone Europe/Brussels
sudo apt update && sudo apt upgrade
cat /etc/os-release
ip -br addr
```

Vérifie que la version affichée est **22.04 LTS** et que l’interface réseau a reçu une adresse IP. Si tu as installé OpenSSH, teste depuis ton PC avec `ssh utilisateur@IP_DE_LA_VM` en remplaçant les deux valeurs.

[Capture Proxmox officielle](https://github.com/proxmox/pve-docs) · [Captures Ubuntu Server 22.04 de Tecmint](https://www.tecmint.com/install-ubuntu-server-22-04/)
