🇬🇧 [English](README.md) | 🇫🇷 Français

# Signe de vie : n8n → Healthchecks.io

Un workflow n8n qui envoie chaque jour un signal à un surveillant externe, Healthchecks.io. C'est **l'absence** de signal qui déclenche l'alerte : on est prévenu même si n8n ou le PC est arrêté.

> Projet d'apprentissage, construit et testé en décembre 2026 sur n8n 2.x auto-hébergé (Docker, Windows).

## Le problème

Un n8n arrêté ne peut pas prévenir qu'il est arrêté. Une alerte d'erreur réagit au **bruit** (un plantage) ; il faut aussi quelque chose qui réagisse au **silence**. C'est le principe du *heartbeat*, ou *dead man's switch*.

## Ce que fait le workflow

```mermaid
flowchart LR
    A[Chaque jour à 10 h<br/>Schedule Trigger] --> B[Ping Healthchecks<br/>HTTP Request]
    B --> C[Confirmer sur Telegram]
    B -. si le ping manque .-> D[Healthchecks.io<br/>alerte sur Telegram]
```

1. Chaque jour à 10 h, n8n appelle l'URL de ping de Healthchecks.io.
2. Un message `✅ n8n est en marche` (avec la date et l'heure) arrive sur Telegram. Ce message est facultatif ; seul le ping compte.
3. Si Healthchecks ne reçoit pas le ping dans les temps, il envoie lui-même une alerte, par e-mail et sur Telegram.

## Les nœuds

| Nom du nœud | Type n8n | Rôle |
|---|---|---|
| Chaque jour à 10 h | Schedule Trigger | Lance le workflow une fois par jour |
| Ping Healthchecks | HTTP Request (GET) | Envoie le signal de vie (Retry On Fail activé) |
| Confirmer sur Telegram | Telegram (Send a text message) | Message ✅ facultatif |

## Prérequis

- n8n (auto-hébergé ou cloud)
- Un compte Healthchecks.io (offre gratuite)
- Un bot Telegram (créé avec @BotFather) et votre Chat ID

## Installation

**Côté Healthchecks.io**
1. Créez un check, par exemple `n8n - Signe de vie`.
2. Réglez son planning : **Period `1 day`**, **Grace Time `1 hour`**.
3. Ajoutez l'intégration Telegram du projet (onglet *Integrations*) et vérifiez qu'elle est activée sur le check.
4. Copiez l'URL de ping du check. Elle est **secrète** : quiconque la possède peut faire croire que n8n tourne.

**Côté n8n**
1. Nouveau workflow → **⋮ → Import from File** → `workflow.json`.
2. Remplacez `VOTRE-UUID-HEALTHCHECKS` dans le nœud *Ping Healthchecks* par votre URL de ping.
3. Créez votre credential Telegram et remplacez `VOTRE_CHAT_ID` dans le nœud *Confirmer sur Telegram*.
4. **⋮ → Settings** :
   - **Timezone** : votre fuseau horaire. Le fichier ne fixe pas de fuseau : sans réglage, n8n utilise celui du serveur (`GENERIC_TIMEZONE`), qui est souvent UTC ou New York ;
   - **Error Workflow** : choisissez votre workflow d'alerte (voir [Alerte erreurs](../02-alerte-erreurs-telegram/README.fr.md)). Le lien enregistré dans le fichier pointe vers l'instance d'origine et doit être refait.
5. Enregistrez puis **publiez** le workflow.

## Tests

- **Panne simulée sans rien casser** : dans Healthchecks, mettez Period `1 minute` et Grace `1 minute`, envoyez un ping (le check passe `Up`), puis attendez : le check passe `Down` et l'alerte arrive. Remettez ensuite `1 day` / `1 hour`.
- **Arrêt complet de n8n** : même réglage court, un ping, puis `docker stop n8n`. L'alerte doit arriver en 2 à 3 minutes. Relancez n8n et exécutez le workflow : le check repasse `Up`.
- ⚠️ Ordre à respecter : **changer la période → pinguer → couper**. Un check qui passe `Down` au moment même où l'on change la période n'envoie pas toujours d'alerte.

## Points d'attention

- Les deux horloges sont indépendantes : n8n décide **quand** le ping part, Healthchecks décide **quand** il l'attend. La période de Healthchecks doit correspondre à la fréquence des pings.
- Le Schedule Trigger ne rattrape pas un déclenchement manqué : si le PC est éteint à 10 h, l'alerte « Down » est normale.
- Pour un arrêt volontaire de n8n, mettez le check en **pause** dans Healthchecks.
- Le heartbeat prouve que n8n **tourne**, pas que les autres workflows produisent un bon résultat. Pour ça, voir [E-mail témoin](../04-email-temoin-smtp/README.fr.md).

## Auteur

B. Oulias, ancien ingénieur support technique chez Dell Technologies, aujourd'hui spécialisé dans les automatisations n8n fiables et surveillées.
