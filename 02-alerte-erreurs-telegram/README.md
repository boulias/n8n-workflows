🇬🇧 English | 🇫🇷 [Français](README.fr.md)

# Error alert: n8n → Telegram

An n8n workflow that sends a Telegram alert as soon as another workflow fails in production. A single alert workflow can monitor all the others.

> Learning project, built and tested in December 2026 on self-hosted n8n 2.x (Docker, Windows).

## The problem

A production workflow runs with nobody watching it. When a step fails (an AI service unavailable, a service refusing the connection…), the error stays buried in the *Executions* tab and nobody is told.

## What the workflow does

```mermaid
flowchart LR
    A[A monitored workflow<br/>fails] --> B[Quand un workflow échoue<br/>Error Trigger]
    B --> C[Alerter sur Telegram]
```

1. Each monitored workflow selects `Alerte erreurs` ("Error alert") in its settings.
2. When one of its production executions fails, n8n automatically runs this workflow and passes it an error report.
3. The message arrives on Telegram (in French):

```
🚨 Échec du workflow : Résumé des e-mails
Étape en échec : Résumer avec Gemini
Erreur : (error message, limited to 600 characters)
Détails : (link to the execution in n8n)
```

That is: failed workflow, failed step, error, details.

The message handles both shapes of n8n's error report:
- error in a step after the trigger → `execution` block (step, message, link);
- error in the **trigger itself** (for example IMAP) → `trigger` block, with no step and no link.

## The nodes

| Node name | n8n type | Role |
|---|---|---|
| Quand un workflow échoue ("When a workflow fails") | Error Trigger | Receives the error report |
| Alerter sur Telegram ("Alert on Telegram") | Telegram (Send a text message) | Sends the 🚨 alert |

## Requirements

- n8n (self-hosted or cloud)
- A Telegram bot (created with @BotFather) and your Chat ID

## Installation

1. In n8n: new workflow → **⋮ → Import from File** → `workflow.json`.
2. Create your Telegram credential (token given by @BotFather).
3. Replace `VOTRE_CHAT_ID` ("your Chat ID") in the *Alerter sur Telegram* node.
4. Save, then **publish** the workflow.
5. In each workflow to monitor: **⋮ → Settings → Error Workflow** → `Alerte erreurs` → Save, then **republish it**.

## Tests

- **Formatting**: *Execute step* on the trigger (n8n provides sample data), then *Execute step* on the Telegram node.
- **Real test**: in a monitored test workflow, cause an error (for example an AI model that does not exist), publish it and trigger it in production. The 🚨 alert must arrive. Then restore the correct configuration.

## Things to watch

- In n8n 2.x, **the error workflow must be published**. Otherwise it appears greyed out (⚠) in the settings and never runs.
- It only reacts to **production executions**, not to manual tests in the editor.
- If the alert itself fails (Telegram unreachable), nothing happens: this is intentional, to avoid loops.
- The "Détails" link points to your n8n address (for example `localhost:5678`): it only opens where n8n is reachable.
- An error is only visible if something runs. For a stopped n8n or a silent failure, see [Heartbeat](../03-signe-de-vie-healthchecks) and [Synthetic test email](../04-email-temoin-smtp).

## Author

B. Oulias, former technical support engineer at Dell Technologies, now specializing in reliable, monitored n8n automations.
