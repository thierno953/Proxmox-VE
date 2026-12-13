# Proxmox VE – P2 · Installer Proxmox VE

## 1. Démarrer sur la clé USB

Branche la clé préparée en P1. Dans le menu de démarrage du serveur, sélectionne la clé puis **Install Proxmox VE (Graphical)**. Accepte la licence avec **I agree**.

![Menu de démarrage de l’installateur Proxmox VE](./assets/pve-grub-menu.png)

## 2. Sélectionner le disque

Dans **Target Harddisk**, choisis le SSD ou le disque prévu pour Proxmox, puis clique sur **Next**.

**Attention. L’installation efface les données des disques sélectionnés.**

![Sélection du disque cible](./assets/pve-select-target-disk.png)

## 3. Régler la région et le compte root

| Champ           | Valeur                  |
| --------------- | ----------------------- |
| Country         | Belgium                 |
| Time zone       | Europe/Brussels         |
| Keyboard layout | Belgium-French (AZERTY) |

Clique sur **Next**.

Définis le mot de passe du compte **root** et renseigne une adresse e-mail.

![Configuration du compte root et de l’adresse e-mail](./assets/pve-set-password.png)

## 4. Configurer le réseau de gestion

Sélectionne la carte réseau reliée à ton LAN. Saisis un nom d’hôte complet, une **IP fixe libre avec son préfixe**, la passerelle et le DNS de ton réseau.

Exemple pour un lab sur `192.168.10.0/24`. Adapte ces valeurs à ton réseau.

| Champ             | Exemple                                        |
| ----------------- | ---------------------------------------------- |
| Hostname (FQDN)   | `pve01.lab.example`                            |
| IP Address (CIDR) | `192.168.10.15/24`                             |
| Gateway           | `192.168.10.1`                                 |
| DNS Server        | `192.168.10.1` si la passerelle fournit le DNS |

![Configuration du réseau de gestion](./assets/pve-setup-network.png)

## 5. Installer et redémarrer

Vérifie le disque et les paramètres réseau dans le récapitulatif, puis clique sur **Install**.

![Récapitulatif avant l’installation](./assets/pve-install-summary.png)

Attends la fin de l’installation. Retire la clé au redémarrage pour démarrer sur le disque.

![Installation de Proxmox VE en cours](./assets/pve-installation.png)

## 6. Ouvrir l’interface web

Depuis un autre PC sur le réseau de gestion, ouvre `https://<IP-Proxmox>:8006`. Connecte-toi avec **root**, le mot de passe défini à l’étape 3 et le domaine **Linux PAM standard authentication**. Vérifie que le nœud apparaît sous **Datacenter**.

![Connexion à l’interface web Proxmox VE](./assets/gui-login-window.png)

## 7. Configurer les dépôts après l’installation

Pour un **lab sans abonnement**, ouvre **Nœud -> Updates -> Repositories**.

1. Sélectionne le dépôt **pve-enterprise** et clique sur **Disable**.
2. Clique sur **Add**, sélectionne **No-Subscription**, puis confirme avec **Add**.

![Écran officiel de gestion des dépôts](./assets/gui-node-repositories.png)

## 8. Mettre Proxmox à jour

Dans **Nœud -> Updates**, clique sur **Refresh** et attends la fin sans erreur. Clique sur **Upgrade**, vérifie les paquets proposés, puis confirme si demandé. Redémarre le nœud si un nouveau noyau a été installé.

[Documentation et captures officielles Proxmox](https://github.com/proxmox/pve-docs/blob/master/pve-installation.adoc) · [Dépôts Proxmox VE](https://github.com/proxmox/pve-docs/blob/master/pve-package-repos.adoc)
