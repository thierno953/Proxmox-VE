# Proxmox VE 9 – P13 · High Availability with Two Nodes and NAS Storage

Configuration HA d’une VM de test sur un cluster Proxmox VE 9 à deux nœuds, avec stockage NFS partagé et un **QDevice externe**.

| Équipement     | Exemple                   | Rôle                     |
| -------------- | ------------------------- | ------------------------ |
| Proxmox 1      | `pve01` · `192.168.10.15` | Nœud de départ           |
| Proxmox 2      | `pve02` · `192.168.10.16` | Nœud de secours          |
| Synology       | `192.168.10.50`           | Disques de la VM via NFS |
| Debian externe | `192.168.10.60`           | QNetd, arbitre du quorum |

Le cluster du P12 doit être opérationnel. L’hôte QNetd doit rester disponible si l’un des deux nœuds s’arrête. Le NAS commun reste un point de panne pour la VM.

## 1. Configurer le QDevice

Sur le **serveur Debian externe**, exécuter avec les droits root.

```bash
apt update && apt install -y corosync-qnetd
systemctl is-active corosync-qnetd
```

Dans **Node -> Shell**, sur **chacun des deux nœuds Proxmox**.

```bash
apt update && apt install -y corosync-qdevice
```

Avec les deux nœuds en ligne, lancer l’association depuis **un seul** nœud. Adapter l’IP à l’hôte Debian. La configuration nécessite un accès SSH autorisé au compte root de cet hôte. Le service QNetd doit être joignable depuis les deux nœuds sur **TCP 5403**.

```bash
pvecm qdevice setup 192.168.10.60
pvecm status
```

Attendre **Quorate: Yes**, **Expected votes: 3** et **Total votes: 3** avant le test. Le cluster peut alors rester quorate avec le nœud survivant et le vote du QDevice.

## 2. Ajouter un stockage NFS partagé

Dans DSM, créer un dossier partagé dédié, par exemple `Proxmox-VMs`. Autoriser **les deux IP Proxmox** en lecture/écriture et relever le chemin de montage exact. Le P8 détaille la configuration du partage DSM.

Dans **Datacenter -> Storage -> Add -> NFS**, définir **ID** sur `nas-ha`, **Server** sur l’IP du NAS et **Export** sur le chemin indiqué par DSM. Choisir **Disk image** dans **Content** et rendre le stockage disponible sur les deux nœuds. La capture montre le même formulaire avec un autre type de contenu.

![Formulaire Add NFS dans Proxmox](./assets/stockage-nfs.jpg)

Dans le **Shell** de chaque nœud, vérifier que `nas-ha` apparaît comme **active**.

```bash
pvesm status
```

Créer une VM de test sur `nas-ha` ou déplacer ses disques avec **VM -> Hardware -> Disk Action -> Move Storage**. Vérifier également l’accès aux disques **EFI** et **TPM** si la VM en utilise. Éjecter les ISO locales, retirer les périphériques physiques propres à un nœud et vérifier que le **Bridge** et le **VLAN Tag** sont utilisables sur les deux hôtes. Le nœud de secours doit disposer d’assez de RAM et de CPU pour redémarrer la VM.

## 3. Ajouter la VM à HA

Sur `pve01`, démarrer la VM de test. Ouvrir **Datacenter -> HA -> Resources -> Add**, sélectionner la VM et régler **Request State** sur **started**. Ajouter la ressource et vérifier son état.

![Ajout d’une VM comme ressource HA](./assets/ha-add-resource.png)

```bash
ha-manager status
```

Vérifier que la ressource `vm:<VMID>` apparaît comme **started** sur `pve01`.

## 4. Tester le failover

Utiliser une VM de lab sauvegardée. Depuis un poste externe, vérifier d’abord que son service répond. Préparer l’accès web ou console à `pve02`, puis simuler une perte d’alimentation sur **pve01 uniquement**, par exemple en éteignant brutalement sa VM hôte si le lab Proxmox est virtualisé. Laisser le NAS, le QDevice et `pve02` allumés.

Sur **pve02 -> Shell**, observer les états.

```bash
pvecm status
ha-manager status
```

1. Vérifier que le nœud survivant conserve **Quorate: Yes**.
2. Attendre la fin de la détection et du **fencing**. Vérifier que la VM passe à **started** sur `pve02`. HA redémarre la VM et le service subit une interruption pendant la bascule.
3. Vérifier le retour du service depuis le poste de test et relever la durée de l’interruption. Si la VM ne repart pas, contrôler le quorum, l’accès NFS et l’état HA avant toute action manuelle.
4. Rallumer `pve01` et vérifier que les deux nœuds sont de nouveau en ligne et que la VM HA tourne sur un seul nœud.

![Vue officielle du statut HA dans Proxmox](./assets/ha-status.png)

[Cluster Manager et QDevice](https://pve.proxmox.com/pve-docs/chapter-pvecm.html) · [High Availability](https://pve.proxmox.com/pve-docs/chapter-ha-manager.html) · [Capture NFS WunderTech](https://www.wundertech.net/how-to-backup-proxmox-to-a-synology-nas/) · [Captures HA officielles](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
