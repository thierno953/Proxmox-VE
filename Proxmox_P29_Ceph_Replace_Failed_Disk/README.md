# Proxmox VE 9 – P29 · Replace a Failed Ceph OSD Disk

Remplacer un disque **OSD** défaillant sur un nœud Proxmox qui reste membre du cluster. Le lab reprend le pool `ceph-vm` du P27 avec trois hôtes, **Size = 3**, **Min. Size = 2** et un domaine de panne CRUSH de type **host**.

L’exemple utilise **un OSD de données par hôte**. Le nouveau disque reçoit un nouvel ID d’OSD. L’ancienne entrée Ceph est purgée après la reconstruction des répliques.

## 1. Confirmer la panne et identifier le disque

Sur **Node -> Shell**, depuis un nœud disponible, coller ce bloc.

```bash
pvecm status
ceph -s
ceph health detail
ceph osd tree
ceph osd df tree
ceph osd pool get ceph-vm size
ceph osd pool get ceph-vm min_size
```

Repérer l’hôte et l’ID de l’OSD **down**. Vérifier que les deux autres hôtes Ceph sont disponibles. Si des PG sont **inactive**, des objets sont **unfound** ou le quorum est perdu, résoudre l’incident avant de retirer un disque.

Sur le **nœud qui héberge le disque**, afficher les disques physiques et l’association Ceph lorsque le disque répond encore.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS
ceph-volume lvm list
```

Comparer le numéro de série à l’inventaire du lab. Si le disque a disparu, utiliser l’inventaire et son emplacement physique. Le nom `/dev/sdX` peut changer après un redémarrage. Vérifier aussi qu’aucun autre OSD n’utilise ce même disque.

![État des OSD dans Proxmox](./assets/osd-status.png)

## 2. Mettre l’ancien OSD hors service et remplacer le disque

1. Dans **Node -> Ceph -> OSD**, vérifier le nom de l’hôte et l’ID de l’OSD défaillant. S’il est encore **in**, sélectionner son entrée et cliquer sur **Out**. Si l’OSD est déjà marqué **out**, passer à la suite. Conserver l’ancienne entrée OSD jusqu’à l’étape 4.
2. Préparer un disque vierge de capacité au moins égale et de classe compatible avec la règle CRUSH du pool. Si le matériel accepte le remplacement à chaud, retirer uniquement le disque défaillant identifié. Sinon, arrêter proprement le nœud dans une fenêtre de maintenance, effectuer l’échange, puis redémarrer. Maintenir les deux autres hôtes disponibles.
3. Relancer `lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS` et relever le numéro de série du disque neuf. La création d’un OSD efface le disque sélectionné.

Avec un seul OSD par hôte, Ceph peut rester dégradé jusqu’à l’ajout du nouveau disque. Conserver **Size = 3** et **Min. Size = 2** pendant l’intervention.

## 3. Créer le nouvel OSD et attendre la reconstruction

Sur le **nœud réparé**, ouvrir **Ceph -> OSD -> Create: OSD**. Sélectionner le disque vierge dont le numéro de série a été vérifié. Confirmer, attendre **TASK OK**, puis relever le nouvel ID.

```bash
ceph osd tree
ceph -s
watch -n 10 ceph -s
```

Vérifier que le nouvel OSD apparaît **up/in** sous le bon hôte et que les PG reviennent à **active+clean**. Quitter `watch` avec **Ctrl+C**. Si la reconstruction ne démarre pas, vérifier la capacité, la classe du disque, la règle CRUSH et les éventuels flags de maintenance.

![Tableau de bord Ceph dans Proxmox](./assets/ceph-dashboard.png)

## 4. Purger l’ancienne entrée OSD

Cette étape retire définitivement l’**ancienne** entrée Ceph. Vérifier l’ID dans `ceph osd tree`, puis saisir cet ID dans le bloc. Il vérifie que l’OSD est **down/out**, exécute **safe-to-destroy** et demande une confirmation avant la purge.

```bash
purger_ancien_osd() {
    local osd confirmation
    ceph osd tree || return 1
    read -r -p "ID numérique de l’ancien OSD : " osd || return 1
    [[ "$osd" =~ ^[0-9]+$ ]] || return 1

    ceph osd dump --format json | python3 -c '
import json
import sys
osd = int(sys.argv[1])
devices = json.load(sys.stdin)["osds"]
sys.exit(0 if any(d["osd"] == osd and d["up"] == 0 and d["in"] == 0
                  for d in devices) else 1)
' "$osd" || {
        printf '%s\n' "L’OSD doit exister et être down/out."
        return 1
    }

    ceph osd safe-to-destroy "$osd" || return 1
    read -r -p "Vérifier qu’il s’agit de l’ancien OSD, puis saisir PURGE : " confirmation || return 1
    [[ "$confirmation" == PURGE ]] || return 1
    ceph osd purge "$osd" --yes-i-really-mean-it
}
purger_ancien_osd
```

Si `safe-to-destroy` échoue, attendre ou diagnostiquer la reconstruction avant de poursuivre. Conserver le disque retiré hors service jusqu’à la validation.

## 5. Valider le remplacement

```bash
ceph -s
ceph osd tree
ceph osd df tree
pvesm status
```

Vérifier que l’ancien OSD a disparu, que le nouveau est **up/in** et que toutes les PG sont **active+clean**. Si **HEALTH_WARN** persiste, consulter `ceph health detail` pour identifier l’alerte. Vérifier le service de la VM de test et comparer le SHA-256 du fichier témoin du P27.

[Proxmox Ceph et opérations OSD](https://pve.proxmox.com/pve-docs/chapter-pveceph.html) · [Ceph safe-to-destroy et purge](https://docs.ceph.com/en/latest/man/8/ceph/) · [Captures officielles Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
