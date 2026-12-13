# Proxmox VE 9 – P24 · Schedule VM Startup and Shutdown with Cron

Programmer une VM de test pour **démarrer à 07:00** et **s’arrêter proprement à 22:00**, du lundi au vendredi. Les horaires suivent le fuseau du nœud Proxmox. Le nœud doit rester allumé et héberger la VM aux heures prévues.

Utiliser une VM locale de test, hors gestion **HA**, sans sauvegarde ou mise à jour en cours à l’heure de l’arrêt. Cette planification reste sur le nœud où elle est créée.

## 1. Vérifier la VM, l’heure et Cron

Dans **Node -> Shell**, coller le bloc.

```bash
qm list
timedatectl status
systemctl is-active cron
```

Noter le **VM ID**. Vérifier l’heure et le fuseau, par exemple **Europe/Brussels**. Si Cron est absent ou inactif, installer et activer le service.

```bash
apt update && apt install -y cron &&
systemctl enable --now cron
```

## 2. Tester un arrêt puis un démarrage manuels

Fermer les applications de la VM de test. Vérifier son nom et confirmer avant l’arrêt. La commande attend jusqu’à 120 secondes et laisse la VM en service si l’arrêt propre échoue.

```bash
tester_cycle_vm() {
    local vmid confirmation
    read -r -p "VM ID de test : " vmid || return 1
    [[ "$vmid" =~ ^[0-9]+$ ]] || return 1
    qm config "$vmid" | grep '^name:' || return 1
    qm status "$vmid" || return 1
    read -r -p "Saisir TEST pour arrêter puis démarrer cette VM : " confirmation || return 1
    [[ "$confirmation" == TEST ]] || return 1
    if [[ "$(qm status "$vmid")" == 'status: running' ]]; then
        qm shutdown "$vmid" --timeout 120 --forceStop 0 || return 1
    fi
    [[ "$(qm status "$vmid")" == 'status: stopped' ]] || return 1
    qm start "$vmid" && qm status "$vmid"
}
tester_cycle_vm
```

Vérifier **status: running** à la fin. Si l’arrêt échoue, vérifier que le système invité accepte la demande d’arrêt et contrôler **QEMU Guest Agent** si celui-ci est utilisé.

## 3. Installer la planification

Dans le même **Shell**, coller le bloc complet et saisir le **même VM ID**. Le bloc crée un fichier dédié à cette VM. Pour changer les horaires plus tard, modifier ce fichier.

```bash
planifier_vm() {
    local vmid fichier confirmation
    read -r -p "VM ID à planifier : " vmid || return 1
    [[ "$vmid" =~ ^[0-9]+$ ]] || return 1
    qm config "$vmid" | grep '^name:' || return 1
    systemctl is-active --quiet cron || return 1
    fichier="/etc/cron.d/p24-vm-$vmid"
    read -r -p "Démarrage à 07:00 et arrêt à 22:00 (lun–ven). Saisir PLANIFIER : " confirmation || return 1
    [[ "$confirmation" == PLANIFIER ]] || return 1
    (
        umask 022
        set -o noclobber
        cat > "$fichier" <<CRON
SHELL=/bin/sh
PATH=/usr/sbin:/usr/bin:/sbin:/bin
0 7 * * 1-5 root if [ "\$(/usr/sbin/qm status $vmid)" = 'status: stopped' ]; then /usr/sbin/qm start $vmid 2>&1 | /usr/bin/logger -t p24-vm-$vmid; fi
0 22 * * 1-5 root if [ "\$(/usr/sbin/qm status $vmid)" = 'status: running' ]; then /usr/sbin/qm shutdown $vmid --timeout 120 --forceStop 0 2>&1 | /usr/bin/logger -t p24-vm-$vmid; fi
CRON
    ) && cat "$fichier"
}
planifier_vm
```

Les cinq champs Cron sont **minute, heure, jour du mois, mois, jour de la semaine**. Dans `/etc/cron.d/`, le champ `root` indique le compte d’exécution. `1-5` correspond au lundi jusqu’au vendredi. Les VM déjà dans l’état attendu sont ignorées.

## 4. Vérifier ou arrêter la planification

Après un horaire prévu, vérifier l’état dans **VM -> Summary** et le résultat dans **Node -> Tasks**. Dans **Node -> Shell**, le bloc suivant affiche l’état de la VM et les journaux.

```bash
read -r -p "VM ID : " vmid
if [[ "$vmid" =~ ^[0-9]+$ ]]; then
    qm status "$vmid"
    journalctl -t "p24-vm-$vmid" --since today --no-pager
    journalctl -u cron --since today --no-pager | grep -F "qm status $vmid)"
fi
```

Pour suspendre la planification, déplacer le fichier hors de `/etc/cron.d/`. Le déplacement ne change pas l’état actuel de la VM.

```bash
read -r -p "VM ID dont la planification doit être suspendue : " vmid
if [[ "$vmid" =~ ^[0-9]+$ ]]; then
    mv -i -- "/etc/cron.d/p24-vm-$vmid" "/root/p24-vm-$vmid.disabled"
fi
```

## Option · Démarrer avec le nœud

**VM -> Options -> Start at boot** déclenche le démarrage quand l’hôte Proxmox redémarre. **Start/Shutdown order** permet de régler l’ordre et les délais entre les VM au démarrage ou à l’arrêt de l’hôte. Pour conserver strictement l’horaire Cron, laisser **Start at boot** désactivé sur cette VM.

![Fenêtre Start/Shutdown order de Proxmox VE](./assets/start-order.png)

[Manuel Proxmox qm](https://pve.proxmox.com/pve-docs/qm.1.html) · [Manuel Debian cron](https://manpages.debian.org/trixie/cron/cron.8.en.html) · [Capture officielle Proxmox](https://github.com/proxmox/pve-docs/blob/master/images/screenshot/gui-qemu-edit-start-order.png)
