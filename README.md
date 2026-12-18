# n8n-workflows

Automatisations n8n fiables et surveillées : chaque workflow prévient quand il tombe en panne.

Projets d'apprentissage documentés au fur et à mesure.

## Les workflows

| Dossier | Rôle |
|---|---|
| [01 · Résumé des e-mails](01-resume-emails-gmail-gemini-telegram) | Gmail → résumé par Gemini → Telegram |
| [02 · Alerte erreurs](02-alerte-erreurs-telegram) | Alerte 🚨 sur Telegram quand un workflow échoue |
| [03 · Signe de vie](03-signe-de-vie-healthchecks) | Signal quotidien vers Healthchecks.io : alerte si n8n est arrêté |
| [04 · E-mail témoin](04-email-temoin-smtp) | E-mail de test quotidien qui traverse toute la chaîne : alerte en cas de panne silencieuse |

Chaque dossier contient le workflow (`workflow.json`, à importer dans n8n) et un README qui explique comment l'installer et le tester. Les valeurs personnelles (Chat ID, URL de ping, adresses e-mail) sont remplacées par des valeurs d'exemple.
