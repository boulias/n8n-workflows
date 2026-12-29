🇬🇧 English | 🇫🇷 [Français](README.fr.md)

# n8n-workflows

Reliable, monitored n8n automations: every workflow tells you when it breaks.

Learning projects, documented step by step.

## The workflows

| Folder | Purpose |
|---|---|
| [01 · Email summary](01-resume-emails-gmail-gemini-telegram) | Gmail → summary by Gemini → Telegram |
| [02 · Error alert](02-alerte-erreurs-telegram) | 🚨 Telegram alert when a workflow fails |
| [03 · Heartbeat](03-signe-de-vie-healthchecks) | Daily signal to Healthchecks.io: alert if n8n is down |
| [04 · Synthetic test email](04-email-temoin-smtp) | Daily test email that runs through the whole chain: alert on silent failures |
| [05 · Prepare workflows for GitHub](05-prepare-workflows-for-github) | Backs up, cleans and checks workflows before publication |
| [06 · Check GitHub repo before commit](06-check-github-repo-before-commit) | Looks for secrets in all text files, README included, before a commit |

Each folder contains the workflow (`workflow.json`, to import into n8n) and a README explaining how to install and test it. Personal values (Chat ID, ping URL, email addresses) are replaced with placeholders.

> Workflows 01 to 04 are in French: node names, Telegram messages and the AI prompt. Their folder names keep their original French names. Workflows 05 and 06 have English node names, but their forms and messages are in French.
