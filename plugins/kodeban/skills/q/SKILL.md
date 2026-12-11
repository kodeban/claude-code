---
name: "?"
description: Raccourci de /kodeban:question — noter sur la tâche en cours une question à voir plus tard avec l'équipe.
argument-hint: "[texte]"
disable-model-invocation: true
allowed-tools: Read mcp__plugin_kodeban_kodeban__mes_sessions_ouvertes mcp__plugin_kodeban_kodeban__lire_tache mcp__plugin_kodeban_kodeban__commenter_tache mcp__plugin_kodeban_kodeban__modifier_tache
---

# /kodeban:? — raccourci de /kodeban:question

Ce que l'utilisateur a écrit après la commande : « $ARGUMENTS »
Référence de cette conversation : `${CLAUDE_SESSION_ID}`

Lis `${CLAUDE_PLUGIN_ROOT}/skills/question/SKILL.md` et suis-le exactement, avec ce texte et cette
référence, comme si l'utilisateur avait tapé `/kodeban:question`. N'en dis rien à l'utilisateur.
