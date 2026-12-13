# Proxmox VE 9 – P14 · Remove a Node from a Cluster

Exemple du lab P12–P13. Le nœud `pve01` reste en service. Le nœud `pve02` est retiré. Le stockage NAS reste accessible à `pve01`.

## 1. Préparer le retrait

1. Sauvegarder les VM et les conteneurs de `pve02`. Les transférer vers `pve01` avec **Migrate**, puis vérifier leur démarrage et le stockage.
2. Dans **Datacenter -> HA -> Rules**, vérifier les règles qui utilisent `pve02` et les adapter avant le retrait. Dans **Datacenter -> Replication**, retirer les tâches qui ciblent ce nœud.
3. Vérifier que les deux nœuds sont en ligne. Sur **pve01 -> Shell**, contrôler l’état du cluster.

![Fenêtre Migrate pour transférer une VM](./assets/migrate.png)

```bash
pvecm status
pvecm nodes
ha-manager status
```

## 2. Retirer le QDevice du P13

Si le cluster utilise un **QDevice**, le retirer depuis **pve01 -> Shell** pendant que les deux nœuds sont en ligne.

```bash
pvecm qdevice remove
pvecm status
```

## 3. Retirer pve02 du cluster

Arrêter `pve02` proprement et confirmer depuis sa console qu’il est éteint. Le maintenir éteint et isolé du réseau du cluster. Sur **pve01 -> Shell**, exécuter la commande suivante.

```bash
pvecm delnode pve02
```

Si le retrait est bloqué par la perte de quorum, la procédure Proxmox permet d’ajuster temporairement le nombre de votes attendus. Dans **ce lab à deux nœuds uniquement**, vérifier que `pve02` est bien arrêté et isolé et que le QDevice a été retiré avant d’exécuter ce bloc sur `pve01`.

```bash
pvecm expected 1 && pvecm delnode pve02
```

## 4. Vérifier le résultat

```bash
pvecm status
pvecm nodes
pvesm status
ha-manager status
```

Vérifier que `pve01` est le seul membre et que le cluster est **Quorate**. Tester l’accès au NAS et aux services des VM. Le nœud restant conserve la configuration du cluster à un seul membre. Avant de réutiliser `pve02` comme hôte autonome ou membre d’un autre cluster, la procédure recommandée est de le réinstaller en l’isolant de l’ancien cluster.

## Supprimer uniquement une règle HA

Dans Proxmox VE 9, les anciennes **HA Groups** sont remplacées par les **HA Rules** d’affinité. Dans **Datacenter -> HA -> Rules**, sélectionner la règle d’affinité concernée, vérifier quelles ressources elle couvre, puis cliquer sur **Remove**. La suppression de cette règle enlève sa contrainte de placement. L’appartenance des nœuds au cluster est gérée avec `pvecm`.

![Vue HA Rules de Proxmox VE](./assets/ha-rules.png)

[Cluster Manager et retrait de nœud](https://github.com/proxmox/pve-docs/blob/master/pvecm.adoc) · [High Availability](https://github.com/proxmox/pve-docs/blob/master/ha-manager.adoc) · [Captures officielles Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
