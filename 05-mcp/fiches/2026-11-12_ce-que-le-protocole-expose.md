---
date: 2026-11-12
axe: specification
source: https://modelcontextprotocol.io/specification/latest
type: primaire
fiabilite: haute
tags: [specification, serveur]
lien-autre-partie: skills
---

## En une phrase

Un serveur MCP expose trois choses, des outils, des ressources et des prompts, à travers
des messages JSON-RPC 2.0, et depuis juillet chaque requête se suffit à elle-même.

## Ce que j'ai retenu

Trois rôles. L'hôte est l'application qui embarque le modèle (Claude, Claude Code, un IDE).
Le client est le connecteur à l'intérieur de l'hôte, un par serveur. Le serveur est le
service qui fournit le contexte et les capacités. L'inspiration revendiquée est le
Language Server Protocol : brancher une fois, servir tous les clients.

Côté serveur, trois primitives.

| Primitive | Qui la déclenche | Ce que c'est |
| --- | --- | --- |
| Tools | le modèle | des fonctions qu'il peut appeler |
| Resources | l'utilisateur ou le modèle | des données à lire, comme un fichier |
| Prompts | l'utilisateur | des modèles de messages et de workflows |

Côté client, il ne reste que l'elicitation, le serveur qui demande une information à
l'utilisateur. Roots, Sampling et Logging sont dépréciés depuis la version 2026-07-28
(voir la fiche du même jour sur cette version).

Deux transports : stdio pour un serveur lancé en sous-processus sur la machine, et
Streamable HTTP pour un serveur distant. L'ancien HTTP+SSE est déprécié.

Le protocole fournit aussi des utilitaires (progression, annulation, abonnements,
complétion, pagination, cache, erreurs) et un cadre d'extensions optionnelles, négociées
par capacités. Trois extensions notables : Tasks pour les opérations longues, MCP Apps pour
afficher de l'interface dans la conversation, et Skills over MCP pour distribuer des
instructions d'agent par un serveur.

Pour écrire un serveur, le tutoriel officiel en Python demande le SDK `mcp` en version
2.0 ou plus et Python 3.10. La classe s'appelle maintenant `MCPServer`, plus `FastMCP`.
On décore une fonction avec `@mcp.tool()`, et les annotations de type plus la docstring
deviennent la définition de l'outil. C'est tout le contrat.

Le piège documenté : en stdio, rien ne doit être écrit sur la sortie standard. Un
`print()` corrompt les messages JSON-RPC et casse le serveur. On journalise avec `logging`,
qui écrit sur stderr.

## Pourquoi ça compte pour le groupe

C'est la réponse à la première moitié de ma première question. Le protocole est petit :
trois primitives serveur, une côté client, deux transports. Ce qui le rend lourd, c'est
l'autorisation, pas la structure.

C'est aussi le point de départ de mon livrable, le serveur minimal. Avec le SDK, un outil
tient en une fonction décorée. Le vrai travail sera dans la configuration et l'accès.

Pour Brice, l'extension Skills over MCP fait passer des skills par un serveur MCP. La
frontière entre nos deux axes devient poreuse : une skill peut arriver par un connecteur
sans qu'on l'ait installée à la main.

## À creuser

Les SDK et quickstarts ont été écrits pour la version 2026-07-28. Les tutoriels de blog
qui utilisent encore `FastMCP` ou `initialize` datent d'avant et ne sont plus fiables.

Lire la page de l'extension Skills over MCP, pas encore ouverte.
