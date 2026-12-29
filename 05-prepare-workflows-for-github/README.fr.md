🇬🇧 [English](README.md) | 🇫🇷 Français

# Préparer des workflows pour GitHub

Un workflow n8n qui prépare d'autres workflows n8n pour leur publication : il sauvegarde l'original, nettoie une copie, cherche les secrets restants, puis écrit le fichier dans le bon dossier d'un dépôt Git local. Le commit et le push restent manuels.

> Projet d'apprentissage, construit et testé en décembre 2026 sur n8n 2.x auto-hébergé (Docker, Windows).

## Le problème

Un workflow n8n exporté peut contenir des valeurs personnelles : Chat ID, adresses e-mail, URL de ping, données de test épinglées. Nettoyer chaque fichier à la main est long, et un seul oubli suffit pour publier un secret. Sur un dépôt public, l'historique le garde même après correction.

## Ce que fait le workflow

```mermaid
flowchart TD
    A[Page 1 : nouveau ou mise à jour ?] --> B[Page 2 : quels workflows ?]
    B --> C[Lire les workflows dans n8n]
    C --> D[Sauvegarder les originaux<br/>hors du dépôt]
    D --> E[Nettoyer une copie]
    E --> F{Reste-t-il un secret ?}
    F -- oui --> G[⛔ Arrêt, rien n'est écrit dans le dépôt]
    F -- non --> H[Trouver les dossiers de destination]
    H --> I[Page 3 : confirmation]
    I --> J[Écrire workflow.json]
```

1. Un formulaire en trois pages demande quoi publier. On peut choisir plusieurs workflows à la fois.
2. Les originaux sont sauvegardés avec la date du jour, dans un dossier hors du dépôt.
3. Une copie ne garde que les champs utiles. Les valeurs personnelles connues sont remplacées par des valeurs d'exemple et les données épinglées sont vidées.
4. La copie est comparée à une **liste noire** de vos vraies valeurs. Si l'une d'elles est trouvée, tout s'arrête. L'erreur donne le nom du secret, jamais sa valeur.
5. Pour une mise à jour, le dossier existant est repris. Pour un nouveau workflow, le numéro suivant est attribué.
6. Après confirmation, `workflow.json` est écrit dans le dépôt.

## Les nœuds

| Nom du nœud | Type n8n | Rôle |
|---|---|---|
| Publication form | n8n Form Trigger | Page 1 : nouveau workflow ou mise à jour |
| List workflows | n8n (Get many workflows) | Lit la liste des workflows |
| Build dropdown list | Code | Construit la liste des choix |
| Select workflows | n8n Form (Next Form Page) | Page 2 : un ou plusieurs workflows |
| Split selection | Code | Un item par workflow choisi |
| Get workflow | n8n (Get a workflow) | Lit le contenu complet |
| Convert to Json file | Convert to File | Un fichier par workflow |
| Save raw backup | Read/Write Files (Write) | Sauvegarde l'original daté |
| Clean workflow | Code | Remplace les valeurs personnelles |
| Read blacklist | Read/Write Files (Read) | Ouvre la liste noire |
| Extract blacklist | Extract from File | La transforme en texte |
| Check for secrets | Code | Arrête tout s'il reste un secret |
| Read published workflows | Read/Write Files (Read) | Ouvre les fichiers déjà dans le dépôt |
| Extract published workflows | Extract from File | Lit leur contenu |
| Assign folders | Code | Trouve ou numérote le dossier |
| Build confirmation | Code | Écrit le message de la page 3 |
| Confirm writing | n8n Form (Next Form Page) | Page 3 : confirmation |
| Create files | Code | Crée les fichiers `workflow.json` |
| Write to repo | Read/Write Files (Write) | Les écrit dans le dépôt |

> Les noms des nœuds sont en anglais, mais les textes des formulaires et les messages d'erreur sont en français. Le code lit certains de ces textes mot pour mot : si vous les modifiez, changez les formulaires et le code ensemble.

## Prérequis

- n8n 2.x auto-hébergé avec Docker (le workflow lit et écrit des fichiers locaux)
- Une clé API n8n
- Un clone local de votre dépôt GitHub, avec un dossier numéroté par workflow (`01-nom/workflow.json`) et au moins un workflow déjà présent
- Un dossier **hors du dépôt** pour les sauvegardes brutes et la liste noire

## Installation

**1. Donner à n8n l'accès aux deux dossiers**

Ajoutez ces options à votre commande `docker run` habituelle, avec vos propres chemins :

```
-e N8N_RESTRICT_FILE_ACCESS_TO=/files
--mount "type=bind,source=CHEMIN_DES_SAUVEGARDES,target=/files/brut"
--mount "type=bind,source=CHEMIN_DU_DEPOT,target=/files/depot"
```

**2. Créer la liste noire**

Dans le dossier des sauvegardes brutes, créez `liste-noire.txt`, avec une ligne `Nom = valeur` par secret. Les lignes qui commencent par `#` sont ignorées, et chaque valeur doit avoir au moins 4 caractères.

```
# Vraies valeurs à ne jamais publier
Chat ID = votre vrai Chat ID
Gmail = votre vraie adresse
```

⚠️ Ce fichier contient vos vraies valeurs : ne le mettez jamais dans le dépôt.

**3. Dans n8n**

1. Créez une clé API (**Settings → n8n API**), puis un credential **n8n API**. Avec Docker, l'URL de base est en général `http://127.0.0.1:5678/api/v1`.
2. Nouveau workflow → **⋮ → Import from File** → `workflow.json`.
3. Choisissez votre credential dans *List workflows* et *Get workflow*.
4. Adaptez les règles de *Clean workflow* à vos propres services.
5. Enregistrez. **Ne publiez pas ce workflow** : il se lance à la main, et un formulaire publié pourrait être ouvert par toute personne qui peut joindre votre n8n.

## Mode d'emploi

1. Cliquez sur **Execute workflow** et remplissez les pages 1 et 2.
2. Pour un nouveau workflow, la page 3 affiche une commande `docker exec n8n mkdir …`. Lancez-la **avant** de confirmer : n8n ne crée pas les dossiers lui-même. La commande suppose que votre conteneur s'appelle `n8n`.
3. Confirmez, puis écrivez les README.
4. Lancez [Contrôler le dépôt GitHub avant commit](../06-check-github-repo-before-commit/README.fr.md).
5. Relisez les changements dans GitHub Desktop, puis faites le commit et le push.

## Tests

| Test | Résultat attendu |
|---|---|
| Mettre à jour des workflows qui n'ont pas changé | Aucun changement dans GitHub Desktop |
| Choisir « nouveau » pour un workflow déjà publié | Erreur qui donne son dossier existant |
| Ajouter à la liste noire un mot sans danger présent dans un workflow | `⛔ PUBLICATION BLOQUÉE`. Retirez ensuite la ligne |

## Points d'attention

- Le contrôle ne trouve que ce qui est dans la liste noire et quelques formes de clés connues. **Relisez toujours les changements avant le commit.**
- Le workflow lit la version **enregistrée** dans n8n : enregistrez d'abord vos modifications.
- Ne laissez pas de données épinglées sur les nœuds : le workflow réutiliserait une ancienne liste ou un ancien contenu.
- Les dossiers sont retrouvés par l'ID du workflow, puis par son nom. Un dossier garde son nom quand le workflow est renommé.
- Les sauvegardes brutes contiennent vos vraies valeurs : gardez-les privées.

## Auteur

B. Oulias, ancien ingénieur support technique chez Dell Technologies, aujourd'hui spécialisé dans les automatisations n8n fiables et surveillées.
