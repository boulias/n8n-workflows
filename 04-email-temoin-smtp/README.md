🇬🇧 English | 🇫🇷 [Français](README.fr.md)

# Synthetic test email: daily test of the whole chain

An n8n workflow that sends itself a test email every day. This "test customer" runs through the whole chain of the [Email summary](../01-resume-emails-gmail-gemini-telegram) workflow: if processing is broken, even without any error message, Healthchecks.io raises an alert.

> Learning project, built and tested in December 2026 on self-hosted n8n 2.x (Docker, Windows).

## The problem

Some failures are **silent**: a workflow unpublished by mistake, a broken Gmail filter, a stuck IMAP connection. Nothing crashes, so no error alert is sent, and n8n keeps running. You need a test that checks that **processing** really works. This is the principle of *synthetic monitoring*.

## What the workflow does

```mermaid
flowchart LR
    A[Chaque jour à 10 h 15<br/>Schedule Trigger] --> B[Envoyer le témoin<br/>Send Email SMTP]
    B --> C[Gmail<br/>filter TEST-N8N]
    C --> D[Email summary<br/>IMAP → Gemini → Telegram]
    D --> E[Ping Healthchecks<br/>check n8n - Email summary]
```

1. Every day at 10:15 am, n8n sends an email to its own Gmail address, with the subject `TEST-N8N témoin du dd/mm/yyyy` ("test email of…").
2. A Gmail filter applies the label watched by the *Email summary* workflow.
3. The test email is summarized by Gemini and the 📩 summary arrives on Telegram, like a real email.
4. The ping at the end of *Email summary* is only sent if everything worked. If it is missing, Healthchecks alerts.

The date in the subject stops Gmail from grouping the test emails into a single conversation.

## The nodes

| Node name | n8n type | Role |
|---|---|---|
| Chaque jour à 10 h 15 ("Every day at 10:15 am") | Schedule Trigger | Sends the test once a day |
| Envoyer le témoin ("Send the test email") | Send Email (SMTP) | Sends the test email |

The time is 15 minutes after the [Heartbeat](../03-signe-de-vie-healthchecks) so that the two messages do not arrive at the same time.

## Requirements

- The [Email summary](../01-resume-emails-gmail-gemini-telegram) workflow, published, with its *Ping Healthchecks* node
- A Gmail account with an **app password** (the same as for IMAP)
- A Healthchecks.io account (free plan)

## Installation

**In Gmail**
- Add a filter: subject contains `TEST-N8N` → apply the `N8N-RESUME` label.

**On Healthchecks.io**
- Create a check `n8n - Email summary` (Period `1 day`, Grace `1 hour`), with the Telegram integration enabled.
- Put its ping URL in the *Ping Healthchecks* node of *Email summary*. This URL is **different** from the Heartbeat one.

**In n8n**
1. New workflow → **⋮ → Import from File** → `workflow.json`.
2. Create an SMTP credential: your Gmail address, the app password, host `smtp.gmail.com`, port `465`, SSL/TLS enabled.
3. Replace `vous@example.com` with your Gmail address in *From Email* and *To Email*.
4. **⋮ → Settings**:
   - **Timezone**: your time zone. The file does not set one: without it, n8n uses the server's time zone (`GENERIC_TIMEZONE`);
   - **Error Workflow**: select your alert workflow (see [Error alert](../02-alerte-erreurs-telegram)). The link saved in the file points to the original instance and must be set again.
5. Save, then **publish** the workflow.

## Test (counter-test)

1. Unpublish *Email summary* to simulate an oversight.
2. Run *Synthetic test email*: no 📩, no error alert, the last ping does not change.
3. In Healthchecks, temporarily set the check to `1 minute` / `1 minute`: it goes `Down` and the alert arrives.
4. Republish *Email summary*: the test email is processed, 📩 arrives and the check goes back `Up`.
5. Set it back to `1 day` / `1 hour`.

## Things to watch

- Test emails stay **unread** in Gmail and would be summarized again when n8n restarts. Clean up regularly: Gmail search `subject:TEST-N8N` → select all → delete.
- The test only checks the `TEST-N8N` filter: an error in the filter for real senders would not be detected.
- If a node is disabled by mistake in *Email summary*, data passes through without doing anything and the ping is still sent: this case is not detected.
- The Schedule Trigger does not catch up on a missed run: if the PC is off at 10:15 am, the next day's alert is normal.

## Author

B. Oulias, former technical support engineer at Dell Technologies, now specializing in reliable, monitored n8n automations.
