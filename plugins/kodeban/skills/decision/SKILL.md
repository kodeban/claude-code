---
description: Noter sur la tâche en cours une décision prise, avec sa raison, pour que l'équipe la retrouve.
argument-hint: "[texte]"
disable-model-invocation: true
allowed-tools: mcp__plugin_kodeban_kodeban__mes_sessions_ouvertes mcp__plugin_kodeban_kodeban__commenter_tache
---

# /kodeban:decision — une décision prise, gardée pour l'équipe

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
**✅ Décision** — <ce qui est décidé, en une phrase>

**Pourquoi** : <la raison>
**Écarté** : <chaque autre piste, avec la raison de l'écarter ; omets la ligne s'il n'y en a pas eu>
**Conséquences** : <ce que ça change ou impose pour la suite ; omets la ligne s'il n'y en a pas>
```

Le texte donné avec la commande est le point de départ : garde son sens, complète-le avec ce que
la conversation apprend. Sans texte : tire la décision de la conversation (la dernière prise) ; si
rien ne s'en dégage, demande « Quelle décision ? » et attends. Ne présente jamais comme décidé ce
qui ne l'a pas été.

Court : quelques lignes, pas un compte rendu. Ni mot de passe, ni clé, ni donnée d'un client.
Jamais la conversation recopiée.

## 3. L'accord

Montre le commentaire et le numéro de la tâche, puis demande « Je l'ajoute à la tâche #<numéro> ? ».
Le commentaire sera lu par l'équipe : rien ne part sans accord. Corrige si l'utilisateur le demande,
puis redemande.

## 4. Ajouter

`commenter_tache` avec le commentaire. Ne touche à rien d'autre : ni la tâche, ni la session.

## 5. Une ligne pour finir

« Décision notée sur la tâche #<numéro>. », puis reprends là où on en était.
