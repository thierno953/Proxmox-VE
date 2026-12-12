# Proxmox VE · Portfolio Validation

Réaliser les tests sur une VM de lab. Ajouter les résultats et les captures prises pendant les essais.

| Test                   | Résultat attendu                                                              | Preuve à joindre                                                        |
| ---------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| P20 · Linux Bridge     | Deux VM sur `vmbr1` communiquent                                              | Configuration du bridge et résultat du ping                             |
| pfSense · DHCP         | Le client reçoit une IP et la passerelle `192.168.50.1`                       | **Status → DHCP Leases** et sortie `ipconfig /all`                      |
| pfSense · Internet     | Résolution DNS et connexion TCP 443 réussies                                  | Sorties de `Resolve-DnsName` et `Test-NetConnection`                    |
| P21 · Accès de gestion | L’accès autorisé fonctionne et le test depuis le réseau non autorisé échoue   | Tests des ports 8006 et 22 depuis les deux postes                       |
| P21 · MFA              | Une nouvelle session demande un code TOTP                                     | Écran du deuxième facteur, sans QR code ni clé de récupération          |
| P15 · Backup & Restore | **TASK OK**, démarrage d’une VM restaurée sous un ID libre, SHA-256 identique | Journal de restauration, console de la VM et comparaison des empreintes |

Pour le test P15, créer un fichier témoin avant la sauvegarde, noter l’empreinte, puis restaurer sous un nouvel ID avec l’interface réseau déconnectée ou sur un bridge isolé. Dans la VM restaurée, recalculer l’empreinte du même fichier.

**Windows PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\p15-restore-test.txt"
```

**Linux**

```bash
sha256sum "$HOME/p15-restore-test.txt"
```
