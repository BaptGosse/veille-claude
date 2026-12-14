---
date: 2026-12-14
axe: confidentialite
source: https://code.claude.com/docs/en/changelog
type: primaire
fiabilite: a-confirmer
tags: [confidentialite, cli]
lien-autre-partie: mcp
---

## En une phrase

En novembre, plusieurs versions de Claude Code durcissent ce qui sort de la machine : adresse e-mail, jetons et demandes de permission.

## Ce que j'ai retenu

- 03/11, version 2.1.318 : Claude Code demande avant qu'un appel web ou shell n'envoie l'adresse e-mail du compte sur le réseau.
- 06/11, version 2.1.319 : nouveau réglage `permissions.denyInsteadOfPrompting`, qui refuse une action au lieu de poser la question.
- 17/11, version 2.1.327 : `claude mcp add-json <nom> -` lit la configuration d'un serveur sur l'entrée standard, donc le jeton n'apparaît plus dans la ligne de commande.

## Pourquoi ça compte pour le groupe

Répond à ma troisième question (ce qui sort du code vu par l'outil). Nathan traite les secrets côté MCP : voir 05-mcp/fiches/2026-12-11_secrets-des-serveurs-mcp.md.

## À creuser

Comment un réglage comme `denyInsteadOfPrompting` s'utilise dans une équipe, et si on peut l'imposer à tous.
