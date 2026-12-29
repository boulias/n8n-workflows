🇬🇧 [English](README.md) | 🇫🇷 Français

# n8n-workflows

Automatisations n8n fiables et surveillées : chaque workflow prévient quand il tombe en panne.

Projets d'apprentissage documentés au fur et à mesure.

## Les workflows

| Dossier | Rôle |
|---|---|
| [01 · Résumé des e-mails](01-email-summary-gmail-gemini-telegram/README.fr.md) | Gmail → résumé par Gemini → Telegram |
| [02 · Alerte erreurs](02-error-alert-telegram/README.fr.md) | Alerte 🚨 sur Telegram quand un workflow échoue |
| [03 · Signe de vie](03-heartbeat-healthchecks/README.fr.md) | Signal quotidien vers Healthchecks.io : alerte si n8n est arrêté |
| [04 · E-mail témoin](04-synthetic-test-email-smtp/README.fr.md) | E-mail de test quotidien qui traverse toute la chaîne : alerte en cas de panne silencieuse |
| [05 · Préparer des workflows pour GitHub](05-prepare-workflows-for-github/README.fr.md) | Sauvegarde, nettoie et contrôle les workflows avant publication |
| [06 · Contrôler le dépôt GitHub avant commit](06-check-github-repo-before-commit/README.fr.md) | Cherche des secrets dans tous les fichiers texte, README compris, avant un commit |

Chaque dossier contient le workflow (`workflow.json`, à importer dans n8n) et un README qui explique comment l'installer et le tester. Les valeurs personnelles (Chat ID, URL de ping, adresses e-mail) sont remplacées par des valeurs d'exemple.

> Les noms des workflows et des nœuds sont en anglais. Les textes à l'intérieur des workflows sont en français : messages Telegram, e-mail témoin et prompt de l'IA (01 à 04), formulaires et messages (05 et 06).
