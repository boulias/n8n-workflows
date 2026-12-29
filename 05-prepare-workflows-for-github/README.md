🇬🇧 English | 🇫🇷 [Français](README.fr.md)

# Prepare workflows for GitHub

An n8n workflow that prepares other n8n workflows for publication: it backs up the original, cleans a copy, looks for remaining secrets, then writes the file into the right folder of a local Git repository. The commit and push stay manual.

> Learning project, built and tested in December 2026 on self-hosted n8n 2.x (Docker, Windows).

## The problem

An exported n8n workflow can contain personal values: Chat ID, email addresses, ping URLs, pinned test data. Cleaning each file by hand is slow, and a single oversight is enough to publish a secret. On a public repository, the history keeps it even after a correction.

## What the workflow does

```mermaid
flowchart TD
    A[Page 1: new or update?] --> B[Page 2: which workflows?]
    B --> C[Read the workflows from n8n]
    C --> D[Save the raw originals<br/>outside the repository]
    D --> E[Clean a copy]
    E --> F{Secret left?}
    F -- yes --> G[⛔ Stop, nothing is written to the repository]
    F -- no --> H[Find the target folders]
    H --> I[Page 3: confirmation]
    I --> J[Write workflow.json]
```

1. A three-page form asks what to publish. Several workflows can be selected at once.
2. The originals are saved with today's date, in a folder outside the repository.
3. A copy keeps only the useful fields. Known personal values are replaced with placeholders and pinned data is emptied.
4. The copy is compared with a **blacklist** of your real values. If one is found, everything stops. The error gives the name of the secret, never its value.
5. For an update, the existing folder is reused. For a new workflow, the next number is assigned.
6. After confirmation, `workflow.json` is written to the repository.

## The nodes

| Node name | n8n type | Role |
|---|---|---|
| Publication form | n8n Form Trigger | Page 1: new workflow or update |
| List workflows | n8n (Get many workflows) | Reads the list of workflows |
| Build dropdown list | Code | Builds the list of choices |
| Select workflows | n8n Form (Next Form Page) | Page 2: one or more workflows |
| Split selection | Code | One item per selected workflow |
| Get workflow | n8n (Get a workflow) | Reads the full content |
| Convert to Json file | Convert to File | One file per workflow |
| Save raw backup | Read/Write Files (Write) | Saves the dated original |
| Clean workflow | Code | Replaces personal values |
| Read blacklist | Read/Write Files (Read) | Opens the blacklist |
| Extract blacklist | Extract from File | Turns it into text |
| Check for secrets | Code | Stops everything if a secret is left |
| Read published workflows | Read/Write Files (Read) | Opens the files already in the repository |
| Extract published workflows | Extract from File | Reads their content |
| Assign folders | Code | Finds or numbers the folder |
| Build confirmation | Code | Writes the message for page 3 |
| Confirm writing | n8n Form (Next Form Page) | Page 3: confirmation |
| Create files | Code | Creates the `workflow.json` files |
| Write to repo | Read/Write Files (Write) | Writes them to the repository |

> Node names are in English, but the form texts and error messages are in French. The code reads some of these texts word for word: if you translate them, change the forms and the code together.

| Form text | Meaning |
|---|---|
| Type de publication | Publication type |
| Nouveau workflow / Mise à jour | New workflow / Update |
| Workflows à préparer | Workflows to prepare |
| Écrire les fichiers | Write the files |

## Requirements

- Self-hosted n8n 2.x with Docker (the workflow reads and writes local files)
- An n8n API key
- A local clone of your GitHub repository, with one numbered folder per workflow (`01-name/workflow.json`) and at least one workflow already in it
- A folder **outside the repository** for raw backups and the blacklist

## Installation

**1. Give n8n access to the two folders**

Add these options to your usual `docker run` command, with your own paths:

```
-e N8N_RESTRICT_FILE_ACCESS_TO=/files
--mount "type=bind,source=PATH_TO_RAW_BACKUPS,target=/files/brut"
--mount "type=bind,source=PATH_TO_REPOSITORY,target=/files/depot"
```

**2. Create the blacklist**

In the raw backup folder, create `liste-noire.txt` ("blacklist"), with one `Name = value` line per secret. Lines starting with `#` are ignored, and each value needs at least 4 characters.

```
# Real values that must never be published
Chat ID = your real Chat ID
Gmail = your real address
```

⚠️ This file contains your real values: never put it in the repository.

**3. In n8n**

1. Create an API key (**Settings → n8n API**), then an **n8n API** credential. With Docker, the base URL is usually `http://127.0.0.1:5678/api/v1`.
2. New workflow → **⋮ → Import from File** → `workflow.json`.
3. Select your credential in *List workflows* and *Get workflow*.
4. Adapt the rules in *Clean workflow* to your own services.
5. Save. **Do not publish this workflow**: it is run by hand, and a published form could be opened by anyone who can reach your n8n.

## How to use it

1. Click **Execute workflow** and fill in pages 1 and 2.
2. For a new workflow, page 3 shows a `docker exec n8n mkdir …` command. Run it **before** confirming: n8n does not create folders itself. The command assumes that your container is named `n8n`.
3. Confirm, then write the README files.
4. Run [Check GitHub repo before commit](../06-check-github-repo-before-commit).
5. Review the changes in GitHub Desktop, then commit and push.

## Tests

| Test | Expected result |
|---|---|
| Update workflows that have not changed | No change shown in GitHub Desktop |
| Choose "new" for a workflow already published | Error giving its existing folder |
| Add a harmless word from a workflow to the blacklist | `⛔ PUBLICATION BLOQUÉE` ("publication blocked"). Then remove the line |

## Things to watch

- The check only finds what is in the blacklist and a few known key formats. **Always review the changes before committing.**
- The workflow reads the **saved** version in n8n: save your changes first.
- Do not leave pinned data on the nodes: the workflow would reuse an old list or old content.
- Folders are matched by workflow ID, then by name. A folder keeps its name when the workflow is renamed.
- Raw backups contain your real values: keep them private.

## Author

B. Oulias, former technical support engineer at Dell Technologies, now specializing in reliable, monitored n8n automations.
