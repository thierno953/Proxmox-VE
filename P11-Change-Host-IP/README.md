# Proxmox VE – P11 · Change the Host IP Address After Moving to a New Network

Changement de l’IPv4 de gestion d’un **nœud autonome** utilisant le bridge `vmbr0`. L’exemple suppose une installation standard avec **ifupdown2**.

| Paramètre | Ancien réseau       | Nouveau réseau      |
| --------- | ------------------- | ------------------- |
| IPv4/CIDR | `192.168.10.15/24`  | `192.168.1.15/24`   |
| Gateway   | `192.168.10.1`      | `192.168.1.1`       |
| Hostname  | `pve01.lab.example` | `pve01.lab.example` |

Adapter les valeurs au réseau réel. Vérifier que la nouvelle IP est libre et hors de la plage DHCP ou réservée. Effectuer l’opération depuis la **console physique du serveur** ou une console hors bande. L’accès web et SSH seront interrompus lors du changement de réseau.

## 1. Vérifier et sauvegarder

Sur la console Proxmox, ouvrir une session `root` et exécuter ce bloc.

```bash
ip -br addr
ip route
hostname -f
command -v ifreload
ls -l /etc/network/interfaces*
```

Repérer le bridge qui porte l’ancienne IP. Si `interfaces.new` existe, traiter les modifications en attente dans **Node -> System -> Network** avant de continuer.

```bash
backup_dir=$(mktemp -d /root/pve-network-before.XXXXXXXX)
cp -a /etc/network/interfaces /etc/hosts "$backup_dir/" &&
printf 'Backup directory: %s\n' "$backup_dir"
```

Noter le chemin affiché pour le retour arrière.

## 2. Modifier le bridge et le fichier hosts

```bash
nano /etc/network/interfaces
```

Dans la section du bridge de gestion, modifier uniquement les lignes `address` et `gateway`. Exemple à adapter dans le fichier.

```text
address 192.168.1.15/24
gateway 192.168.1.1
```

Conserver les lignes `bridge-ports`, les paramètres VLAN et les autres interfaces. Dans **nano**, enregistrer avec **Ctrl+O**, **Entrée**, puis quitter avec **Ctrl+X**.

![Modification de l’adresse du bridge dans /etc/network/interfaces](./assets/interfaces.png)

```bash
nano /etc/hosts
```

Sur la ligne qui associe l’ancienne IP au nœud, remplacer uniquement l’adresse. Conserver les noms existants et l’entrée `localhost`.

```text
192.168.1.15 pve01.lab.example pve01
```

![Mise à jour de l’adresse du nœud dans /etc/hosts](./assets/hosts.png)

Les captures illustrent les fichiers avec les adresses d’un autre environnement.

## 3. Appliquer et vérifier

Relier le serveur au nouveau réseau. Depuis la console, appliquer la configuration puis contrôler le résultat.

```bash
ifreload -a &&
ip -br addr show vmbr0 &&
ip route show default &&
getent hosts "$(hostname -f)"
```

Pour l’exemple, tester la passerelle avec `ping -c 3 192.168.1.1`. Depuis un poste du nouveau réseau, ouvrir **https://192.168.1.15:8006**. Si les serveurs DNS ont changé, mettre à jour **Node -> System -> DNS -> Edit**. Mettre aussi à jour l’enregistrement DNS du nom du nœud s’il existe. Vérifier la connectivité des VM qui utilisent le bridge.

## 4. Revenir à l’ancienne configuration

Rebrancher le serveur sur l’ancien réseau. Dans la même console, exécuter le bloc suivant. Dans une nouvelle session, renseigner d’abord `backup_dir` avec le chemin noté à l’étape 1.

```bash
test -n "$backup_dir" &&
test -f "$backup_dir/interfaces" &&
test -f "$backup_dir/hosts" &&
cp -a "$backup_dir/interfaces" /etc/network/interfaces &&
cp -a "$backup_dir/hosts" /etc/hosts &&
ifreload -a
```

[Documentation réseau Proxmox VE](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#sysadmin_network_configuration) · [Captures WunderTech](https://www.wundertech.net/how-to-change-the-ip-address-of-proxmox-ve/)
