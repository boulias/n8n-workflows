🇬🇧 English | 🇫🇷 [Français](README.fr.md)

# Email summary: Gmail → Gemini → Telegram

An n8n workflow that reads important emails, has them summarized by an AI and sends the summary to Telegram. External monitoring raises an alert if it stops, even without any error message.

> Learning project, built and tested in December 2026 on self-hosted n8n 2.x (Docker, Windows).

## The problem

Some emails need a quick reaction, but nobody can watch their inbox all day. And when an automation breaks, you often only notice when it is too late.

## What the workflow does

```mermaid
flowchart LR
    A[Gmail<br/>label N8N-RESUME] --> B[Email Trigger<br/>IMAP]
    B --> C[Résumer avec Gemini]
    C --> D[Envoyer sur Telegram]
    D --> E[Ping Healthchecks]
```

1. A Gmail filter applies the `N8N-RESUME` label to selected emails (by sender).
2. n8n watches this label over IMAP and picks up unread emails.
3. Gemini summarizes each email in 3 bullet points, ending with an "Action required" line.
4. The summary is sent to Telegram: `📩 subject + summary`.
5. A ping is sent to Healthchecks.io **only if everything worked**.

The node names are in French: *Résumer avec Gemini* = "Summarize with Gemini", *Envoyer sur Telegram* = "Send to Telegram". The prompt asks Gemini to answer in French; you can change the language in the node.

## Reliability

This workflow is part of a set designed so that **no failure goes unnoticed**:

| Situation | Who alerts you |
|---|---|
| A step fails (Gemini, Telegram…) | An alert workflow sends 🚨 to Telegram |
| n8n or the PC is down | Healthchecks.io (external monitoring) |
| Silent failure (workflow unpublished, broken filter…) | A daily synthetic test email runs through the whole chain; if the ping is missing, Healthchecks alerts |

Each monitor was validated by a **counter-test**: the failure was triggered on purpose to check that the alert arrives.

The monitoring workflows are in this repository: [Error alert](../02-alerte-erreurs-telegram), [Heartbeat](../03-signe-de-vie-healthchecks) and [Synthetic test email](../04-email-temoin-smtp).

## Requirements

- n8n (self-hosted or cloud)
- A Gmail account with 2-Step Verification and an **app password**
- A Google Gemini API key (aistudio.google.com)
- A Telegram bot (created with @BotFather) and your Chat ID
- A Healthchecks.io account (free plan)

## Installation

1. In n8n: new workflow → **⋮ → Import from File** → `workflow.json`.
2. Create your own credentials: IMAP (`imap.gmail.com`, port 993, SSL), Google Gemini, Telegram.
3. Replace the placeholders:
   - `VOTRE_CHAT_ID` ("your Chat ID") in the *Envoyer sur Telegram* node;
   - `VOTRE-UUID-HEALTHCHECKS` ("your Healthchecks UUID") in the *Ping Healthchecks* node.
4. In Gmail: create the `N8N-RESUME` label (exact case), a filter that applies it, and tick "Show in IMAP".
5. Save, then **publish** the workflow.

## Things to watch

- The IMAP label name must match the case **exactly**. A case mismatch can block the workflow without any error message.
- Emails stay unread in Gmail (action `Nothing`): an unread email may be summarized twice when n8n restarts.
- On the free Gemini plan, content you send may be used by Google: only use this workflow for non-sensitive emails.

## Author

B. Oulias, former technical support engineer at Dell Technologies, now specializing in reliable, monitored n8n automations.
