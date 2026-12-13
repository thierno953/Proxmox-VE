# Proxmox VE 9 – P21 · Host Hardening

Durcissement d’un nœud autonome avec mises à jour, accès d’administration contrôlé et MFA. Exemple avec l’hôte `192.168.10.15` et le poste d’administration `192.168.10.25`. Adapter les adresses. Préparer un accès par console locale ou hors bande avant de modifier le pare-feu ou SSH.

## 1. Mettre à jour et limiter l’exposition

Dans **Node -> Updates -> Repositories**, vérifier les dépôts adaptés à l’abonnement. Lancer **Refresh**, puis **Upgrade**. Planifier un redémarrage si le noyau a été mis à jour.

Conserver l’administration sur le réseau de gestion. Au niveau du routeur ou pare-feu amont, restreindre le trafic inter-VLAN vers **TCP 8006** et **TCP 22** aux sources d’administration autorisées. Conserver ces ports hors des redirections WAN. Si des postes non autorisés partagent le même VLAN que Proxmox, le pare-feu amont ne filtre pas leurs échanges directs avec le nœud.

## 2. Créer un compte nominatif et activer le MFA

1. Dans **Datacenter -> Permissions -> Users -> Add**, créer un compte nominatif dans **Proxmox VE authentication server** (`pve`). Dans **Permissions -> Add -> User Permission**, définir le chemin et le rôle selon les tâches. Exemple pour la consultation seule : **Path -> /**, **Role -> PVEAuditor**.
2. Ouvrir **Datacenter -> Permissions -> Two Factor -> Add -> TOTP** et sélectionner le compte. Scanner le QR code avec l’application MFA et valider un code courant.
3. Depuis la session du compte concerné, générer des **Recovery Keys** si l’option est disponible. Les conserver hors ligne et tester la connexion dans une fenêtre privée, en gardant la session d’administration ouverte. Protéger aussi le compte d’administration privilégié utilisé au quotidien.

![Menu Two Factor de Proxmox](./assets/gui-datacenter-two-factor.png)

## 3. Activer le pare-feu Proxmox

Les réglages ci-dessous visent le pare-feu classique `pve-firewall` d’un nœud autonome. Depuis la console, sauvegarder les réglages existants avant édition.

```bash
backup_dir=$(mktemp -d /root/p21-firewall.XXXXXXXX)
for fichier in /etc/pve/firewall/cluster.fw "/etc/pve/nodes/$(hostname -s)/host.fw"; do
    if [ -f "$fichier" ]; then
        cp -a "$fichier" "$backup_dir/"
    fi
done
printf 'Sauvegarde des fichiers existants : %s\n' "$backup_dir"
```

Dans **Datacenter -> Firewall -> IPSet**, créer l’ensemble `management` et ajouter l’adresse du poste d’administration, par exemple `192.168.10.25/32`. Vérifier les règles existantes, puis dans **Datacenter -> Firewall -> Options** activer **Firewall**, régler **Input Policy -> DROP** et conserver **Output Policy -> ACCEPT**. Dans **Node -> Firewall -> Options**, vérifier que **Firewall** est activé.

Proxmox applique des exceptions intégrées pour certains services de gestion et ajoute le réseau du cluster à l’IPSet de gestion lorsqu’il est défini. Tester les accès réels avant de considérer la restriction validée. Pour un cluster, conserver les flux Corosync et de migration entre nœuds.

```bash
pve-firewall status
```

Depuis le poste autorisé puis un poste non autorisé, lancer les mêmes tests dans PowerShell. Le port 8006 doit répondre depuis le poste autorisé. Le port 22 doit répondre uniquement là où SSH a été prévu. Si le test du poste non autorisé réussit, vérifier les règles et isoler la gestion dans un VLAN dédié ou appliquer un contrôle sur le chemin réseau.

```powershell
Test-NetConnection 192.168.10.15 -Port 8006
Test-NetConnection 192.168.10.15 -Port 22
```

En cas de verrouillage, rétablir l’accès depuis la console locale. Pour ce lab avec le pare-feu classique, `pve-firewall stop` désactive temporairement le filtrage. Corriger la configuration, relancer avec `pve-firewall start`, puis refaire les tests.

## 4. Utiliser une clé SSH

Installer la clé publique du poste d’administration pour le compte SSH autorisé. Tester une nouvelle connexion par clé avant de modifier l’authentification. Un compte du realm `pve` dans l’interface web est distinct d’un compte système SSH.

Si tous les administrateurs concernés disposent d’un accès par clé sur ce nœud autonome, créer un fichier dans `/etc/ssh/sshd_config.d/` contenant `PasswordAuthentication no` et `KbdInteractiveAuthentication no`. Vérifier les valeurs effectives avant de recharger, puis tester une seconde connexion avant de fermer la première.

```bash
sshd -t &&
sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication) '
```

Lorsque les deux valeurs sont à `no`, appliquer la configuration.

```bash
systemctl reload ssh
```

[Proxmox Firewall](https://github.com/proxmox/pve-docs/blob/master/pve-firewall.adoc) · [Proxmox User Management](https://pve.proxmox.com/pve-docs/chapter-pveum.html) · [Capture Two Factor](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
