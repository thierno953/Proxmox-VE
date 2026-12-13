# Proxmox VE 9 – P12 · Set Up a Cluster and Migrate a VM

Création d’un cluster Proxmox VE 9, ajout d’un second nœud et migration d’une VM de test.

| Nœud    | IP d’exemple    | Rôle                             |
| ------- | --------------- | -------------------------------- |
| `pve01` | `192.168.10.15` | Création du cluster et VM source |
| `pve02` | `192.168.10.16` | Nœud à joindre et destination    |

## 1. Préparer les nœuds

Utiliser des noms d’hôte distincts, des IP fixes, des versions Proxmox VE 9 à jour et des horloges synchronisées. Vérifier la communication entre les nœuds sur le réseau Corosync. Si un pare-feu les sépare, autoriser **TCP 22** et **UDP 5405–5412** entre leurs adresses.

Sur chaque nœud, ouvrir **Node -> Shell**.

```bash
hostname -f
ip -br addr
timedatectl status
pveversion
```

**Avant le Join.** Le nœud `pve02` doit être autonome et vide de VM et de conteneurs. L’adhésion remplace sa configuration `/etc/pve`, y compris sa configuration de stockage. Sauvegarder et déplacer les VM existantes avant de joindre ce nœud.

## 2. Créer le cluster sur pve01

Ouvrir **Datacenter -> Cluster -> Create Cluster**. Saisir `lab-pve` dans **Cluster Name**. Pour **Link 0**, sélectionner l’adresse locale utilisée pour Corosync, ici `192.168.10.15`. Cliquer sur **Create** et attendre **TASK OK**.

![Fenêtre Create Cluster](./assets/cluster-create.png)

Dans **Datacenter -> Cluster**, ouvrir **Join Information** et copier les informations d’adhésion.

![Fenêtre Join Information](./assets/cluster-join-information.png)

## 3. Joindre pve02 et vérifier le quorum

Sur `pve02`, ouvrir **Datacenter -> Cluster -> Join Cluster**. Coller les informations dans **Information**, saisir le mot de passe **root** de `pve01` et sélectionner l’adresse locale de `pve02` pour **Link 0**. Cliquer sur **Join**. Si la session web se déconnecte, se reconnecter après la fin de l’adhésion.

![Fenêtre Join Cluster du second nœud](./assets/cluster-join.png)

Dans **Node -> Shell**, coller ces commandes.

```bash
pvecm status
pvecm nodes
```

Vérifier **Quorate: Yes** et la présence de **pve01** et **pve02**. Avec deux nœuds et sans **QDevice**, la perte d’un nœud fait perdre le quorum. Pour conserver le quorum après la perte d’un membre, prévoir trois nœuds votants ou un **QDevice** externe pour deux nœuds.

## 4. Migrer une VM vers pve02

1. Sauvegarder une VM de test. Vérifier l’espace disponible sur le stockage cible, le **Bridge** et le **VLAN Tag**. Retirer les ISO locales ou périphériques USB/PCI non disponibles sur la cible.
2. Pour un premier essai, cliquer sur **Shutdown** et attendre **Stopped**. Sélectionner la VM sur `pve01`, cliquer sur **Migrate**, puis choisir `pve02` dans **Target node**.
3. Si les disques sont locaux, choisir **Target storage** lorsqu’il est proposé, par exemple `local-lvm`, et vérifier que ce stockage accepte **Disk image**. Pour des disques sur un stockage partagé accessible aux deux nœuds, le stockage reste accessible depuis la cible.

![Fenêtre Migrate avec sélection du nœud cible](./assets/qemu-migrate.png)

4. Cliquer sur **Migrate** et attendre **TASK OK**. Vérifier que la VM apparaît sous `pve02`, puis cliquer sur **Start**. Contrôler le démarrage dans **Console**, puis tester le réseau et les services.

Pour un essai à chaud, laisser la VM démarrée et sélectionner **Online** si proposé. La migration à chaud exige des CPU compatibles, une configuration réseau compatible et l’absence de périphériques non migrables. Vérifier la compatibilité des CPU avant l’essai, surtout si la VM utilise le type **host**.

Les captures officielles illustrent les menus avec les noms et adresses utilisés par la documentation Proxmox.

[Proxmox Cluster Manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html) · [Proxmox Virtual Machines et Migration](https://pve.proxmox.com/pve-docs/chapter-qm.html) · [Captures officielles](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
