# Lab · Install pfSense on Proxmox VE

pfSense route le LAN des VM vers le réseau amont. Le nœud Proxmox garde sa passerelle de gestion actuelle.

| Interface   | Bridge             | Configuration                                           |
| ----------- | ------------------ | ------------------------------------------------------- |
| WAN pfSense | `vmbr0`            | DHCP sur le réseau amont, par exemple `192.168.10.0/24` |
| LAN pfSense | `vmbr1`            | `192.168.50.1/24`                                       |
| VM cliente  | `vmbr1` uniquement | DHCP `192.168.50.100–192.168.50.199`                    |

## 1. Créer la VM pfSense

Télécharger le média d’installation depuis Netgate, décompresser l’ISO si nécessaire et l’importer dans **Node -> local -> ISO Images -> Upload**.

Dans **Create VM**, utiliser **2 vCPU**, **4 Gio de RAM**, **32 Gio de disque** et l’ISO pfSense. Configurer deux interfaces **VirtIO** dans **VM -> Hardware**, avec `net0` sur `vmbr0` et `net1` sur `vmbr1`. Relever leurs adresses MAC.

Démarrer sur l’ISO et suivre l’installateur. Après redémarrage, utiliser **Assign Interfaces** dans la console si nécessaire. Associer **WAN** à la MAC de `net0` et **LAN** à celle de `net1`. Relever les noms détectés, généralement `vtnet0` et `vtnet1`.

## 2. Régler le LAN et le WAN

Dans la console pfSense, ouvrir **Set interface(s) IP address**, sélectionner **LAN**, saisir `192.168.50.1` avec un préfixe `24`, puis activer le serveur DHCP sur le LAN avec la plage du tableau.

Connecter la VM cliente à `vmbr1` en DHCP. Depuis cette VM, ouvrir [https://192.168.50.1](https://192.168.50.1) et terminer **Setup Wizard**. Définir un nouveau mot de passe admin. Vérifier **Interfaces -> WAN -> IPv4 Configuration Type -> DHCP**. Si le réseau amont utilise des adresses privées, décocher **Block private networks and loopback addresses** sur le **WAN de ce lab**, puis appliquer.

Dans **System -> Advanced -> Networking**, vérifier que **Disable hardware checksum offload** est coché lorsque les interfaces utilisent VirtIO. Enregistrer et redémarrer si le réglage a été modifié. Vérifier ensuite **Firewall -> NAT -> Outbound -> Automatic outbound NAT** et la règle LAN autorisant le trafic sortant.

![Réglage du checksum offload dans pfSense](./assets/virtio-offload.png)

## 3. Vérifier depuis la VM cliente

Exemple Windows à exécuter dans PowerShell après connexion au bridge `vmbr1`.

```powershell
ipconfig /all
ping 192.168.50.1
Resolve-DnsName example.com
Test-NetConnection example.com -Port 443
```

La VM doit recevoir une IP de la plage DHCP, utiliser `192.168.50.1` comme passerelle et réussir le test TCP 443. Sans bail, vérifier le bridge et **Status -> DHCP Leases**. Si le LAN répond mais qu’Internet ne fonctionne pas, vérifier le bail WAN, la passerelle dans **Status -> Gateways**, puis les règles et le NAT.

[Média pfSense Netgate](https://www.netgate.com/download) · [Guide Netgate pour Proxmox et capture VirtIO](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html)
