🇬🇧 English | 🇫🇷 [Français](README.fr.md)

# Check GitHub repo before commit

An n8n workflow that reads the text files of a local Git repository, README files included, and looks for secrets before you commit. It changes nothing: it only shows what to correct, with the file and line number.

> Learning project, built and tested in December 2026 on self-hosted n8n 2.x (Docker, Windows).

## The problem

[Prepare workflows for GitHub](../05-prepare-workflows-for-github) cleans the `workflow.json` files, but README files are written by hand. A real address or a ping URL can easily slip into an example. This workflow is the last check before the commit.

## What the workflow does

```mermaid
flowchart LR
    A[Start check] --> B[Read the blacklist]
    B --> C[Read the repository files]
    C --> D[Check every line]
    D --> E{Something found?}
    E -- yes --> F[⛔ File, line, name of the secret]
    E -- no --> G[✅ Nothing found]
```

1. It reads the **blacklist**, a private file containing your real values.
2. It reads the `.md`, `.json`, `.txt`, `.yml` and `.yaml` files of the repository.
3. On each line, it looks for the blacklist values and for known formats: email address, Healthchecks URL, Telegram token, Google, n8n and GitHub keys, `sk-` API keys, Bearer token.
4. It shows one line per problem, with the name of the secret but never its value. If all is well, it shows the number of files checked.

## The nodes

| Node name | n8n type | Role |
|---|---|---|
| Start check | Manual Trigger | Starts the check by hand |
| Read blacklist | Read/Write Files (Read) | Opens the blacklist |
| Extract blacklist | Extract from File | Turns it into text |
| Read repo files | Read/Write Files (Read) | Opens the text files of the repository |
| Extract file texts | Extract from File | Reads their content |
| Check repo | Code | Looks for secrets line by line |

> Node names are in English, but the results are shown in French: `⛔ À CORRIGER` means "to be corrected", and `✅ … fichiers contrôlés, rien trouvé` means "… files checked, nothing found".

## Requirements

- Self-hosted n8n 2.x with Docker (the workflow reads local files)
- A local clone of your GitHub repository
- The `liste-noire.txt` file ("blacklist"), stored **outside the repository**

## Installation

1. Give n8n access to the two folders and create the blacklist: see steps 1 and 2 of [Prepare workflows for GitHub](../05-prepare-workflows-for-github#installation). The setup is the same for both workflows.
2. New workflow → **⋮ → Import from File** → `workflow.json`.
3. Save. There is no credential to create and nothing to publish.

## How to use it

1. Before each commit, click **Execute workflow**.
2. Open the output of *Check repo*.
3. If you see ⛔, correct the lines shown and run it again.
4. If you see ✅, review the changes in GitHub Desktop, then commit.

## Tests

- **Normal test**: on a clean repository, the result is ✅ with the number of files.
- **Counter-test**: add a harmless word that appears in your files to the blacklist. ⛔ lines must appear with the right files and line numbers. Then remove the word.

## Things to watch

- The check does not block the commit: remember to run it, and read the result.
- It reads the current files, **not the Git history**. A secret that has already been pushed must be revoked.
- It only finds blacklist values and known formats. It does not replace your own review or GitHub's push protection.
- Images and other file types are not checked.
- Addresses ending in `example.com` and `users.noreply.github.com` are accepted on purpose.

## Author

B. Oulias, former technical support engineer at Dell Technologies, now specializing in reliable, monitored n8n automations.
