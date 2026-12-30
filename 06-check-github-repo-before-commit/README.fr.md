🇬🇧 [English](README.md) | 🇫🇷 Français

# Contrôler le dépôt GitHub avant commit

Un workflow n8n qui lit les fichiers texte d'un dépôt Git local, README compris, et cherche des secrets avant le commit. Il ne modifie rien : il montre seulement ce qu'il faut corriger, avec le fichier et le numéro de ligne.

> Projet d'apprentissage, construit et testé en décembre 2026 sur n8n 2.x auto-hébergé (Docker, Windows).

## Le problème

[Préparer des workflows pour GitHub](../05-prepare-workflows-for-github/README.fr.md) nettoie les fichiers `workflow.json`, mais les README sont écrits à la main. Une vraie adresse ou une URL de ping peut facilement se glisser dans un exemple. Ce workflow est le dernier contrôle avant le commit.

## Ce que fait le workflow

```mermaid
flowchart LR
    A[Start check] --> B[Lire la liste noire]
    B --> C[Lire les fichiers du dépôt]
    C --> D[Contrôler chaque ligne]
    D --> E{Quelque chose trouvé ?}
    E -- oui --> F[⛔ Fichier, ligne, nom du secret]
    E -- non --> G[✅ Rien trouvé]
```

1. Il lit la **liste noire**, un fichier privé qui contient vos vraies valeurs.
2. Il lit les fichiers `.md`, `.json`, `.txt`, `.yml` et `.yaml` du dépôt.
3. Sur chaque ligne, il cherche les valeurs de la liste noire et des formes connues : adresse e-mail, URL Healthchecks, token Telegram, clés Google, n8n et GitHub, clés API en `sk-`, jeton Bearer.
4. Il affiche une ligne par problème, avec le nom du secret mais jamais sa valeur. Si tout va bien, il affiche le nombre de fichiers contrôlés.

## Les nœuds

| Nom du nœud | Type n8n | Rôle |
|---|---|---|
| Start check | Manual Trigger | Lance le contrôle à la main |
| Read blacklist | Read/Write Files (Read) | Ouvre la liste noire |
| Extract blacklist | Extract from File | La transforme en texte |
| Read repo files | Read/Write Files (Read) | Ouvre les fichiers texte du dépôt |
| Extract file texts | Extract from File | Lit leur contenu |
| Check repo | Code | Cherche les secrets ligne par ligne |

## Prérequis

- n8n 2.x auto-hébergé avec Docker (le workflow lit des fichiers locaux)
- Un clone local de votre dépôt GitHub
- Le fichier `liste-noire.txt`, rangé **hors du dépôt**

## Installation

1. Donnez à n8n l'accès aux deux dossiers et créez la liste noire : voir les étapes 1 et 2 de [Préparer des workflows pour GitHub](../05-prepare-workflows-for-github/README.fr.md#installation). La préparation est la même pour les deux workflows.
2. Nouveau workflow → **⋮ → Import from File** → `workflow.json`.
3. Enregistrez. Il n'y a aucun credential à créer et rien à publier.

## Mode d'emploi

1. Avant chaque commit, cliquez sur **Execute workflow**.
2. Ouvrez la sortie de *Check repo*.
3. Si vous voyez ⛔, corrigez les lignes indiquées et relancez.
4. Si vous voyez ✅, relisez les changements dans GitHub Desktop, puis faites le commit.

## Tests

- **Test normal** : sur un dépôt propre, le résultat est ✅ avec le nombre de fichiers.
- **Contre-épreuve** : ajoutez à la liste noire un mot sans danger présent dans vos fichiers. Des lignes ⛔ doivent apparaître avec les bons fichiers et numéros de ligne. Retirez ensuite le mot.

## Points d'attention

- Le contrôle ne bloque pas le commit : il faut penser à le lancer, et lire le résultat.
- Il lit les fichiers actuels, **pas l'historique Git**. Un secret déjà envoyé sur GitHub doit être révoqué.
- Il ne trouve que les valeurs de la liste noire et les formes connues. Il ne remplace ni votre relecture ni la push protection de GitHub.
- Les images et les autres types de fichiers ne sont pas contrôlés.
- Les adresses en `example.com` et `users.noreply.github.com` sont acceptées volontairement.

## Auteur

B. Oulias, ancien ingénieur support technique chez Dell Technologies, aujourd'hui spécialisé dans les automatisations n8n fiables et surveillées.
