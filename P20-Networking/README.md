# Proxmox VE 9 – P20 · Linux Bridges and VLANs

Un **Linux Bridge** relie les interfaces réseau des VM comme un switch. Le lab conserve `vmbr0` pour la gestion et le réseau amont. Il ajoute `vmbr1` pour le futur LAN pfSense.

| Bridge  | Port physique          | IP Proxmox                          | Usage                          |
| ------- | ---------------------- | ----------------------------------- | ------------------------------ |
| `vmbr0` | Carte réseau existante | `192.168.10.15/24` dans cet exemple | Gestion Proxmox et WAN pfSense |
| `vmbr1` | Aucun                  | Aucune                              | LAN interne du lab             |

## 1. Créer le bridge isolé

Depuis une console locale ou hors bande, relever la configuration.

```bash
ip -br addr
ip route
bridge link
cp -a /etc/network/interfaces "/root/interfaces-p20-$(date +%F-%H%M%S).bak"
```

Ouvrir **Node -> System -> Network -> Create -> Linux Bridge**. Saisir **Name -> vmbr1**, laisser **IPv4/CIDR**, **Gateway**, **IPv6** et **Bridge ports** vides. Cocher **Autostart**. Cliquer sur **Create -> Apply Configuration**. Conserver les réglages existants de `vmbr0`.

![Écran Network de Proxmox dans la documentation Netgate](./assets/bridges.png)

## 2. Tester deux VM sur le bridge

Dans chaque VM de test, raccorder une interface à **vmbr1** via **Hardware -> Network Device -> Edit**. Utiliser uniquement ce réseau pour le test.

![Sélection du bridge dans l’assistant de création d’une VM](./assets/gui-create-vm-network.png)

Dans deux VM Linux, exécuter `ip -br link` pour identifier leur interface. L’exemple utilise `ens18`. Adapter le nom au besoin. Sur la première VM.

```bash
sudo ip link set ens18 up
sudo ip addr add 192.168.50.10/24 dev ens18
```

Sur la seconde VM.

```bash
sudo ip link set ens18 up
sudo ip addr add 192.168.50.11/24 dev ens18
ping -c 3 192.168.50.10
```

Le ping doit répondre entre les VM. Les adresses de test sont temporaires. Redémarrer la VM cliente ou retirer son IP de test avant de passer au DHCP dans le lab pfSense.

## 3. Comprendre le VLAN Tag

Pour prolonger le lab, créer un **second bridge isolé** `vmbr2` et cocher **VLAN aware**. Raccorder deux interfaces de test à `vmbr2` avec le même **VLAN Tag**, par exemple `30`. Avec deux IP dans le même sous-réseau, le ping doit fonctionner. Modifier le tag d’une VM vers `40` et observer que le ping ne passe plus.

Sur un bridge connecté à un switch physique, le port amont doit transporter les VLAN nécessaires. Conserver le réseau de gestion actuel pour ce premier exercice.

[Documentation réseau Proxmox](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#sysadmin_network_configuration) · [Capture Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot) · [Capture Netgate](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html)
