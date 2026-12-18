🇬🇧 [English](README.md) | 🇫🇷 Français

# Alerte erreurs : n8n → Telegram

Un workflow n8n qui envoie une alerte sur Telegram dès qu'un autre workflow échoue en production. Un seul workflow d'alerte peut surveiller tous les autres.

> Projet d'apprentissage, construit et testé en décembre 2026 sur n8n 2.x auto-hébergé (Docker, Windows).

## Le problème

Un workflow en production tourne sans que personne ne le regarde. Quand une étape échoue (une IA indisponible, un service qui refuse la connexion…), l'erreur reste enfouie dans l'onglet *Executions* et personne n'est prévenu.

## Ce que fait le workflow

```mermaid
flowchart LR
    A[Un workflow surveillé<br/>échoue] --> B[Quand un workflow échoue<br/>Error Trigger]
    B --> C[Alerter sur Telegram]
```

1. Chaque workflow surveillé désigne `Alerte erreurs` dans ses réglages.
2. Quand une de ses exécutions de production échoue, n8n lance automatiquement ce workflow et lui transmet un rapport d'erreur.
3. Le message arrive sur Telegram :

```
🚨 Échec du workflow : Résumé des e-mails
Étape en échec : Résumer avec Gemini
Erreur : (message d'erreur, limité à 600 caractères)
Détails : (lien vers l'exécution dans n8n)
```

Le message gère les deux formes du rapport d'erreur de n8n :
- erreur dans une étape après le déclencheur → bloc `execution` (étape, message, lien) ;
- erreur dans le **déclencheur lui-même** (par exemple IMAP) → bloc `trigger`, sans étape ni lien.

## Les nœuds

| Nom du nœud | Type n8n | Rôle |
|---|---|---|
| Quand un workflow échoue | Error Trigger | Reçoit le rapport d'erreur |
| Alerter sur Telegram | Telegram (Send a text message) | Envoie l'alerte 🚨 |

## Prérequis

- n8n (auto-hébergé ou cloud)
- Un bot Telegram (créé avec @BotFather) et votre Chat ID

## Installation

1. Dans n8n : nouveau workflow → **⋮ → Import from File** → `workflow.json`.
2. Créez votre credential Telegram (token donné par @BotFather).
3. Remplacez `VOTRE_CHAT_ID` dans le nœud *Alerter sur Telegram*.
4. Enregistrez puis **publiez** le workflow.
5. Dans chaque workflow à surveiller : **⋮ → Settings → Error Workflow** → `Alerte erreurs` → Save, puis **republiez-le**.

## Tests

- **Mise en forme** : *Execute step* sur le déclencheur (n8n fournit des données d'exemple), puis *Execute step* sur le nœud Telegram.
- **Test réel** : dans un workflow de test surveillé, provoquez une erreur (par exemple un modèle d'IA qui n'existe pas), publiez-le et déclenchez-le en production. L'alerte 🚨 doit arriver. Remettez ensuite la bonne configuration.

## Points d'attention

- En n8n 2.x, **le workflow d'erreur doit être publié**. Sinon, il apparaît grisé (⚠) dans les réglages et ne se déclenche jamais.
- Il ne réagit qu'aux **exécutions de production**, pas aux tests manuels dans l'éditeur.
- Si l'alerte elle-même échoue (Telegram injoignable), rien ne se passe : c'est voulu, pour éviter les boucles.
- Le lien « Détails » pointe vers l'adresse de votre n8n (par exemple `localhost:5678`) : il ne s'ouvre que là où n8n est accessible.
- Une erreur ne se voit que si quelque chose s'exécute. Pour un n8n arrêté ou une panne silencieuse, voir [Signe de vie](../03-signe-de-vie-healthchecks/README.fr.md) et [E-mail témoin](../04-email-temoin-smtp/README.fr.md).

## Auteur

B. Oulias, ancien ingénieur support technique chez Dell Technologies, aujourd'hui spécialisé dans les automatisations n8n fiables et surveillées.
