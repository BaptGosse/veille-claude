---
date: 2026-12-11
axe: securite
source: https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security
type: primaire
fiabilite: haute
tags: [securite, integration, serveur]
lien-autre-partie: claude-code
---

## En une phrase

Un serveur MCP local reçoit ses secrets, clés d'API et jetons, par variables
d'environnement, et le risque principal n'est pas le protocole mais l'endroit où ces
secrets restent écrits en clair.

## Ce que j'ai retenu

Le guide « Local Server Security » du protocole donne trois règles.

1. **Un secret par serveur, pas global.** On passe la clé dans la configuration du serveur
   qui en a besoin, pas dans une variable exportée dans tout le terminal. Sinon chaque
   serveur lancé hérite de toutes les clés.
2. **Pas de secret durable en clair dans un fichier de configuration.** On utilise le
   gestionnaire de secrets du système (Trousseau sur macOS, gestionnaire d'identifiants
   Windows, Secret Service sous Linux) quand le client le permet.
3. **Des jetons courts plutôt que des clés fixes**, et une rotation de tout ce qu'un serveur
   compromis a pu voir.

Claude Code a suivi la même direction ces dernières semaines.

| Date | Changement |
| --- | --- |
| 17 novembre | `claude mcp add-json <nom> -` lit la configuration sur l'entrée standard : le jeton ne passe plus par la ligne de commande, donc plus par l'historique du shell |
| 9 décembre | la connexion OAuth choisit son port local, réglable avec `--callback-port` |
| 11 décembre | `claude mcp get` masque les en-têtes et variables secrètes, un `Authorization` s'affiche `[REDACTED]` |

Pour un serveur distant, le secret est un jeton OAuth, stocké par le client et pas dans la
configuration. Retirer le serveur ne le révoque pas : il faut `claude mcp logout` avant
`claude mcp remove`.

## Pourquoi ça compte pour le groupe

Ça complète ma troisième question par le côté le plus concret. Une entreprise qui laisse ses
développeurs brancher des serveurs MCP doit savoir où finissent les clés. Un `.mcp.json`
versionné dans un dépôt qui contient un jeton en clair, c'est une fuite.

Pour Marin, le changement du 11 décembre casse les scripts qui lisaient la sortie de
`claude mcp get` pour récupérer un jeton. C'est voulu, mais une équipe qui automatisait
ça doit migrer.

## À creuser

Ce que propose `headersHelper` dans Claude Code : un programme qui fournit les en-têtes au
moment de la connexion, ce qui évite d'écrire le jeton nulle part.
