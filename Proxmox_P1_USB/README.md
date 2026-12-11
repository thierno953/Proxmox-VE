# Proxmox VE – P1 · Créer une clé USB bootable

Télécharge l’[ISO de Proxmox VE](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso) et [Rufus pour Windows](https://rufus.ie/fr/).

**Attention. Rufus efface le contenu de la clé USB sélectionnée.**

## 1. Sélectionner la clé et l’ISO

Branche la clé USB et ouvre Rufus. Choisis ta clé dans **Périphérique**, clique sur **SÉLECTION** et ouvre le fichier `proxmox-ve_*.iso`.

![Rufus avec la clé USB et l’ISO Proxmox VE sélectionnées](./assets/01.png)

## 2. Écrire l’ISO en mode DD

Clique sur **DÉMARRER**. Si Rufus propose de télécharger GRUB, clique sur **Non**. Choisis le **mode DD** si Rufus te donne le choix. S’il annonce que seul le mode DD est disponible, clique sur **OK**. Vérifie le nom et la capacité de la clé avant de confirmer l’effacement.

![Rufus indique que seul le mode DD est disponible](./assets/02.png)

## 3. Vérifier la clé

Attends que la barre soit entièrement verte et affiche **PRÊT**. Ferme Rufus et éjecte la clé. Branche-la au serveur, sélectionne-la dans le menu de démarrage et vérifie que le menu d’installation de Proxmox VE s’affiche.

![Rufus affiche PRÊT sur une barre verte après l’écriture](./assets/03.png)

[Guide officiel Proxmox VE](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf#page=36) · [Captures de Dominique Renaudeau, Rufus 4.5 et Proxmox VE 8.2-1](https://artheodoc.fr/wp-content/uploads/2024/08/Utiliser_Rufus_pour_creer_une_cle_USB_bootable_pour_l_installation_de_Proxmox_8_2-1_MBR.pdf)
