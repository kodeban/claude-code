---
description: Noter sur la tâche en cours une question à voir plus tard avec l'équipe (commentaire et « besoin d'aide »).
argument-hint: "[texte]"
disable-model-invocation: true
allowed-tools: mcp__plugin_kodeban_kodeban__mes_sessions_ouvertes mcp__plugin_kodeban_kodeban__lire_tache mcp__plugin_kodeban_kodeban__commenter_tache mcp__plugin_kodeban_kodeban__modifier_tache
---

# /kodeban:question — une question pour l'équipe, sans déranger personne

Ce que l'utilisateur a écrit après la commande : « $ARGUMENTS »
Référence de cette conversation : `${CLAUDE_SESSION_ID}`

Parle en français courant, en phrases courtes, sans jargon et sans nom d'outil.

Si un outil KodeBan ne répond pas (pas encore autorisé, accès révoqué, site éteint) : dis-le en une
phrase, ajoute « Branchez KodeBan : tapez `/mcp`, choisissez kodeban, puis authentifiez-vous. », et
arrête-toi.

## 1. La tâche

Appelle `mes_sessions_ouvertes` **sans aucun argument**. La tâche est celle de la session de cette
conversation : celle dont la référence (`sessionRef`) est celle de cette conversation, ou celle que
cette conversation a ouverte, quels que soient son poste et son dossier.

Pas de session dans cette conversation : demande « Sur quelle tâche ? (son numéro) » et attends.
N'ouvre jamais de session pour cette commande.

## 2. Le commentaire

Rédige un commentaire en Markdown simple, lisible par un collègue qui n'a pas suivi la conversation :

```
**❓ Question** — <la question, en une phrase>

**Contexte** : <où on en était, ce qui fait naître la question>
**Pistes envisagées** : <chaque piste, avec ce qui la rend tentante ou gênante>
**En attendant** : <ce qui a été fait ou choisi provisoirement, ou « rien, on peut continuer sans »>
```

Le texte donné avec la commande est le point de départ : garde son sens, complète-le avec ce que
la conversation apprend. Sans texte : tire la question de la conversation (le dernier point resté
ouvert) ; si rien ne s'en dégage, demande « Quelle question ? » et attends.

Court : quelques lignes, pas un compte rendu. Ni mot de passe, ni clé, ni donnée d'un client.
Jamais la conversation recopiée.

## 3. L'accord

Montre le commentaire et le numéro de la tâche, puis demande « Je l'ajoute à la tâche #<numéro> ? ».
Le commentaire sera lu par l'équipe : rien ne part sans accord. Corrige si l'utilisateur le demande,
puis redemande.

## 4. Ajouter

1. `commenter_tache` avec le commentaire.
2. Lis la tâche (`lire_tache`). Si `help` est déjà vrai, ne touche à rien. Sinon `modifier_tache`
   avec `help: true` et la `version` lue : la tâche remonte dans « Demandes d'aide » chez les
   membres du projet, sans que personne soit prévenu. Version changée entre-temps : relis la tâche
   et recommence. Refusé parce que la tâche est dans une colonne de fin : laisse le commentaire,
   dis-le dans la ligne de fin.

Ne touche pas à la session, ni à la colonne de la tâche.

## 5. Une ligne pour finir

« Question notée sur la tâche #<numéro>, visible dans les demandes d'aide de l'équipe. » (ou, sans
demande d'aide : « Question notée sur la tâche #<numéro>. »), puis reprends là où on en était.
