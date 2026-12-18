🇬🇧 English | 🇫🇷 [Français](README.fr.md)

# Heartbeat: n8n → Healthchecks.io

An n8n workflow that sends a daily signal to an external monitor, Healthchecks.io. It is the **absence** of the signal that triggers the alert: you are warned even if n8n or the PC is down.

> Learning project, built and tested in December 2026 on self-hosted n8n 2.x (Docker, Windows).

## The problem

A stopped n8n cannot tell you that it has stopped. An error alert reacts to **noise** (a crash); you also need something that reacts to **silence**. This is the principle of a *heartbeat*, or *dead man's switch*.

## What the workflow does

```mermaid
flowchart LR
    A[Chaque jour à 10 h<br/>Schedule Trigger] --> B[Ping Healthchecks<br/>HTTP Request]
    B --> C[Confirmer sur Telegram]
    B -. if the ping is missing .-> D[Healthchecks.io<br/>alert on Telegram]
```

1. Every day at 10 am, n8n calls the Healthchecks.io ping URL.
2. A `✅ n8n est en marche` ("n8n is running") message, with the date and time, is sent to Telegram. This message is optional; only the ping matters.
3. If Healthchecks does not receive the ping in time, it sends an alert itself, by email and on Telegram.

## The nodes

| Node name | n8n type | Role |
|---|---|---|
| Chaque jour à 10 h ("Every day at 10 am") | Schedule Trigger | Runs the workflow once a day |
| Ping Healthchecks | HTTP Request (GET) | Sends the heartbeat (Retry On Fail enabled) |
| Confirmer sur Telegram ("Confirm on Telegram") | Telegram (Send a text message) | Optional ✅ message |

## Requirements

- n8n (self-hosted or cloud)
- A Healthchecks.io account (free plan)
- A Telegram bot (created with @BotFather) and your Chat ID

## Installation

**On Healthchecks.io**
1. Create a check, for example `n8n - Heartbeat`.
2. Set its schedule: **Period `1 day`**, **Grace Time `1 hour`**.
3. Add the project's Telegram integration (*Integrations* tab) and check that it is enabled on the check.
4. Copy the check's ping URL. It is **secret**: anyone who has it can make it look like n8n is running.

**In n8n**
1. New workflow → **⋮ → Import from File** → `workflow.json`.
2. Replace `VOTRE-UUID-HEALTHCHECKS` ("your Healthchecks UUID") in the *Ping Healthchecks* node with your ping URL.
3. Create your Telegram credential and replace `VOTRE_CHAT_ID` ("your Chat ID") in the *Confirmer sur Telegram* node.
4. **⋮ → Settings**:
   - **Timezone**: your time zone. The file does not set one: without it, n8n uses the server's time zone (`GENERIC_TIMEZONE`), which is often UTC or New York;
   - **Error Workflow**: select your alert workflow (see [Error alert](../02-alerte-erreurs-telegram)). The link saved in the file points to the original instance and must be set again.
5. Save, then **publish** the workflow.

## Tests

- **Simulated failure without breaking anything**: in Healthchecks, set Period `1 minute` and Grace `1 minute`, send a ping (the check goes `Up`), then wait: the check goes `Down` and the alert arrives. Then set it back to `1 day` / `1 hour`.
- **n8n fully stopped**: same short settings, one ping, then `docker stop n8n`. The alert must arrive within 2 to 3 minutes. Restart n8n and run the workflow: the check goes back `Up`.
- ⚠️ Keep this order: **change the period → ping → stop**. A check that goes `Down` at the very moment the period is changed does not always send an alert.

## Things to watch

- The two clocks are independent: n8n decides **when** the ping is sent, Healthchecks decides **when** it expects it. The Healthchecks period must match the ping frequency.
- The Schedule Trigger does not catch up on a missed run: if the PC is off at 10 am, a "Down" alert is normal.
- For a planned n8n shutdown, **pause** the check in Healthchecks.
- The heartbeat proves that n8n **is running**, not that other workflows produce a correct result. For that, see [Synthetic test email](../04-email-temoin-smtp).

## Author

B. Oulias, former technical support engineer at Dell Technologies, now specializing in reliable, monitored n8n automations.
