🇬🇧 [English](README.md) | 🇫🇷 Français

# E-mail témoin : test quotidien de toute la chaîne

Un workflow n8n qui s'envoie chaque jour un e-mail de test. Ce « client témoin » traverse toute la chaîne du workflow [Résumé des e-mails](../01-resume-emails-gmail-gemini-telegram/README.fr.md) : si le traitement est en panne, même sans aucun message d'erreur, Healthchecks.io prévient.

> Projet d'apprentissage, construit et testé en décembre 2026 sur n8n 2.x auto-hébergé (Docker, Windows).

## Le problème

Certaines pannes sont **silencieuses** : un workflow dépublié par oubli, un filtre Gmail cassé, une connexion IMAP bloquée. Rien ne plante, donc aucune alerte d'erreur ne part, et n8n continue de tourner. Il faut un test qui vérifie que **le traitement** fonctionne vraiment. C'est le principe de la *surveillance synthétique*.

## Ce que fait le workflow

```mermaid
flowchart LR
    A[Chaque jour à 10 h 15<br/>Schedule Trigger] --> B[Envoyer le témoin<br/>Send Email SMTP]
    B --> C[Gmail<br/>filtre TEST-N8N]
    C --> D[Résumé des e-mails<br/>IMAP → Gemini → Telegram]
    D --> E[Ping Healthchecks<br/>check n8n - Résumé e-mails]
```

1. Chaque jour à 10 h 15, n8n envoie un e-mail à sa propre adresse Gmail, avec l'objet `TEST-N8N témoin du jj/mm/aaaa`.
2. Un filtre Gmail lui applique le libellé surveillé par *Résumé des e-mails*.
3. Le témoin est résumé par Gemini et le résumé 📩 arrive sur Telegram, comme un vrai e-mail.
4. Le ping placé à la fin de *Résumé des e-mails* ne part que si tout a fonctionné. S'il manque, Healthchecks alerte.

La date dans l'objet empêche Gmail de regrouper les témoins dans une seule conversation.

## Les nœuds

| Nom du nœud | Type n8n | Rôle |
|---|---|---|
| Chaque jour à 10 h 15 | Schedule Trigger | Lance l'envoi une fois par jour |
| Envoyer le témoin | Send Email (SMTP) | Envoie l'e-mail témoin |

L'heure est décalée de 15 minutes par rapport à [Signe de vie](../03-signe-de-vie-healthchecks/README.fr.md) pour que les deux messages n'arrivent pas en même temps.

## Prérequis

- Le workflow [Résumé des e-mails](../01-resume-emails-gmail-gemini-telegram/README.fr.md), publié, avec son nœud *Ping Healthchecks*
- Un compte Gmail avec un **mot de passe d'application** (le même que pour l'IMAP)
- Un compte Healthchecks.io (offre gratuite)

## Installation

**Côté Gmail**
- Ajoutez un filtre : objet contenant `TEST-N8N` → appliquer le libellé `N8N-RESUME`.

**Côté Healthchecks.io**
- Créez un check `n8n - Résumé e-mails` (Period `1 day`, Grace `1 hour`), avec l'intégration Telegram activée.
- Mettez son URL de ping dans le nœud *Ping Healthchecks* de *Résumé des e-mails*. Cette URL est **différente** de celle de *Signe de vie*.

**Côté n8n**
1. Nouveau workflow → **⋮ → Import from File** → `workflow.json`.
2. Créez un credential SMTP : votre adresse Gmail, le mot de passe d'application, hôte `smtp.gmail.com`, port `465`, SSL/TLS activé.
3. Remplacez `vous@example.com` par votre adresse Gmail dans *From Email* et *To Email*.
4. **⋮ → Settings** :
   - **Timezone** : votre fuseau horaire. Le fichier ne fixe pas de fuseau : sans réglage, n8n utilise celui du serveur (`GENERIC_TIMEZONE`) ;
   - **Error Workflow** : choisissez votre workflow d'alerte (voir [Alerte erreurs](../02-alerte-erreurs-telegram/README.fr.md)). Le lien enregistré dans le fichier pointe vers l'instance d'origine et doit être refait.
5. Enregistrez puis **publiez** le workflow.

## Test (contre-épreuve)

1. Dépubliez *Résumé des e-mails* pour simuler un oubli.
2. Exécutez *E-mail témoin* : aucun 📩, aucune alerte d'erreur, le dernier ping ne bouge pas.
3. Dans Healthchecks, réglez temporairement le check sur `1 minute` / `1 minute` : il passe `Down` et l'alerte arrive.
4. Republiez *Résumé des e-mails* : le témoin est traité, 📩 arrive et le check repasse `Up`.
5. Remettez `1 day` / `1 hour`.

## Points d'attention

- Les témoins restent **non lus** dans Gmail et seraient résumés à nouveau au redémarrage de n8n. Faites régulièrement le ménage : recherche Gmail `subject:TEST-N8N` → tout sélectionner → supprimer.
- Le témoin ne teste que le filtre `TEST-N8N` : une erreur dans le filtre des vrais expéditeurs ne serait pas détectée.
- Si un nœud est désactivé par erreur dans *Résumé des e-mails*, les données passent sans rien faire et le ping part quand même : ce cas n'est pas détecté.
- Le Schedule Trigger ne rattrape pas un déclenchement manqué : si le PC est éteint à 10 h 15, l'alerte du lendemain est normale.

## Auteur

B. Oulias, ancien ingénieur support technique chez Dell Technologies, aujourd'hui spécialisé dans les automatisations n8n fiables et surveillées.
