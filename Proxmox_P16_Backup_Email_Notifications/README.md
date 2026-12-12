# Proxmox VE 9 – P16 · Backup Email Notifications

Configuration d’une cible SMTP et d’une règle qui envoie un e-mail après chaque sauvegarde VZDump, en cas de réussite ou d’échec. La tâche de sauvegarde du P15 sert d’exemple.

## 1. Ajouter la cible SMTP

Ouvrir **Datacenter -> Notifications -> Notification Targets -> Add -> SMTP**.

Exemple avec Gmail. Activer la validation en deux étapes sur le compte Google et créer un **App Password** si l’option est disponible. Les paramètres SMTP dépendent du fournisseur.

| Champ                   | Exemple Gmail                          |
| ----------------------- | -------------------------------------- |
| Endpoint Name           | `smtp-backup`                          |
| Enable                  | Coché                                  |
| Server                  | `smtp.gmail.com`                       |
| Encryption              | **STARTTLS**                           |
| Port                    | `587`                                  |
| Authenticate            | Coché                                  |
| Username                | Adresse Gmail complète de l’expéditeur |
| Password                | Mot de passe d’application Google      |
| From Address            | Même adresse que **Username**          |
| Additional Recipient(s) | Adresse de réception des alertes       |

Pour cet exemple, laisser **Recipient(s)** vide et renseigner l’adresse dans **Additional Recipient(s)**. Conserver le mot de passe dans le formulaire Proxmox et masquer les identifiants réels avant de publier une capture.

![Fenêtre Add SMTP dans Proxmox VE](./assets/smtp.png)

Cliquer sur **Add**, sélectionner `smtp-backup`, puis cliquer sur **Test**. Vérifier la réception du message dans la boîte de réception ou les indésirables. Ce test valide la cible SMTP.

![Cibles et règles dans Datacenter Notifications](./assets/notifications.png)

## 2. Filtrer les notifications de sauvegarde

Dans **Datacenter -> Notifications -> Notification Matchers**, cliquer sur **Add**.

| Onglet            | Paramètre                                                                                                 |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| General           | Nom `backup-email`, règle activée                                                                         |
| Match Rules       | Ajouter **Match Field** avec **Match Type -> Exact**, **Field -> Notification Type**, **Value -> vzdump** |
| Targets to Notify | Sélectionner `smtp-backup`                                                                                |

Enregistrer. Ajouter uniquement la règle `vzdump` pour recevoir les succès et les échecs. La capture officielle montre également des filtres d’horaire et de sévérité propres à son exemple.

![Règle Match Field configurée avec la valeur vzdump](./assets/matcher.png)

## 3. Tester avec une sauvegarde réelle

1. Ouvrir **Datacenter -> Backup**, sélectionner la tâche du P15, puis cliquer sur **Edit -> Notifications**.
2. Régler **Notification Mode** sur **Notification System** et enregistrer.
3. Sélectionner la tâche, cliquer sur **Run now** et attendre **TASK OK**.
4. Vérifier la réception de l’e-mail de sauvegarde. Comparer son résultat au journal affiché dans **Tasks**.

![Onglet Notifications de la fenêtre Edit Backup Job](./assets/backup-job.png)

## Dépannage

| Symptôme                                              | Vérification                                                                                             |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Le bouton **Test** échoue                             | Vérifier le serveur, le port, le mode de chiffrement, l’adresse d’envoi et le mot de passe SMTP.         |
| Le test arrive, mais aucun e-mail après la sauvegarde | Vérifier **Notification System**, la règle `vzdump` et la cible sélectionnée dans **Targets to Notify**. |
| Une sauvegarde génère plusieurs messages              | Vérifier si plusieurs matchers envoient le même événement vers des cibles différentes.                   |

Pour vérifier la connexion STARTTLS depuis **Node -> Shell** dans l’exemple Gmail, exécuter ce bloc.

```bash
getent ahosts smtp.gmail.com &&
timeout 15 openssl s_client -starttls smtp -connect smtp.gmail.com:587 \\
  -servername smtp.gmail.com -verify_hostname smtp.gmail.com -verify_return_error -brief </dev/null
```

[Documentation Proxmox Notifications](https://github.com/proxmox/pve-docs/blob/master/notifications.adoc) · [Mots de passe d’application Google](https://support.google.com/accounts/answer/185833?hl=fr) · [Captures officielles Proxmox](https://github.com/proxmox/pve-docs/tree/master/images/screenshot)
