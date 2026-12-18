🇬🇧 [English](README.md) | 🇫🇷 Français

# Résumé des e-mails : Gmail → Gemini → Telegram

Un workflow n8n qui lit les e-mails importants, les fait résumer par une IA et envoie le résumé sur Telegram. Une surveillance externe prévient s'il s'arrête, même sans message d'erreur.

> Projet d'apprentissage, construit et testé en décembre 2026 sur n8n 2.x auto-hébergé (Docker, Windows).

## Le problème

Certains e-mails demandent une réaction rapide, mais on ne peut pas surveiller sa boîte en permanence. Et quand une automatisation tombe en panne, on ne s'en rend souvent compte que trop tard.

## Ce que fait le workflow

```mermaid
flowchart LR
    A[Gmail<br/>libellé N8N-RESUME] --> B[Email Trigger<br/>IMAP]
    B --> C[Résumer avec Gemini]
    C --> D[Envoyer sur Telegram]
    D --> E[Ping Healthchecks]
```

1. Un filtre Gmail applique le libellé `N8N-RESUME` aux e-mails choisis (selon l'expéditeur).
2. n8n surveille ce libellé en IMAP et prend les e-mails non lus.
3. Gemini résume chaque e-mail en 3 points, avec une ligne « Action requise ».
4. Le résumé arrive sur Telegram : `📩 objet + résumé`.
5. Un ping est envoyé à Healthchecks.io **seulement si tout a fonctionné**.

## La fiabilité

Ce workflow fait partie d'un ensemble pensé pour qu'**aucune panne ne passe inaperçue** :

| Situation | Qui prévient |
|---|---|
| Une étape échoue (Gemini, Telegram…) | Un workflow d'alerte envoie 🚨 sur Telegram |
| n8n ou le PC est arrêté | Healthchecks.io (surveillance externe) |
| Panne silencieuse (workflow dépublié, filtre cassé…) | Un e-mail témoin quotidien traverse toute la chaîne ; si le ping manque, Healthchecks alerte |

Chaque surveillance a été validée par une **contre-épreuve** : on a provoqué la panne pour vérifier que l'alerte arrive.

Les workflows de surveillance sont dans ce dépôt : [Alerte erreurs](../02-alerte-erreurs-telegram/README.fr.md), [Signe de vie](../03-signe-de-vie-healthchecks/README.fr.md) et [E-mail témoin](../04-email-temoin-smtp/README.fr.md).

## Prérequis

- n8n (auto-hébergé ou cloud)
- Un compte Gmail avec la validation en deux étapes et un **mot de passe d'application**
- Une clé API Google Gemini (aistudio.google.com)
- Un bot Telegram (créé avec @BotFather) et votre Chat ID
- Un compte Healthchecks.io (offre gratuite)

## Installation

1. Dans n8n : nouveau workflow → **⋮ → Import from File** → `workflow.json`.
2. Créez vos propres credentials : IMAP (`imap.gmail.com`, port 993, SSL), Google Gemini, Telegram.
3. Remplacez les valeurs d'exemple :
   - `VOTRE_CHAT_ID` dans le nœud *Envoyer sur Telegram* ;
   - `VOTRE-UUID-HEALTHCHECKS` dans le nœud *Ping Healthchecks*.
4. Dans Gmail : créez le libellé `N8N-RESUME` (casse exacte), un filtre qui l'applique, et cochez « Afficher dans IMAP ».
5. Enregistrez puis **publiez** le workflow.

## Points d'attention

- Le nom du libellé IMAP doit respecter **exactement** les majuscules. Une erreur de casse peut bloquer le workflow sans aucun message d'erreur.
- Les e-mails restent non lus dans Gmail (action `Nothing`) : un e-mail non lu peut être résumé deux fois au redémarrage de n8n.
- Avec l'offre gratuite de Gemini, les contenus envoyés peuvent servir à Google : n'utilisez ce workflow que pour des e-mails non sensibles.

## Auteur

B. Oulias, ancien ingénieur support technique chez Dell Technologies, aujourd'hui spécialisé dans les automatisations n8n fiables et surveillées.