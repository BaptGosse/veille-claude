---
date: 2026-11-12
axe: specification
source: https://blog.modelcontextprotocol.io/posts/2026-07-28/
type: primaire
fiabilite: haute
tags: [specification, integration]
lien-autre-partie: claude-code
---

## En une phrase

La version 2026-07-28 supprime les sessions du protocole : MCP passe d'un échange
bidirectionnel avec état à du requête-réponse, et beaucoup de code existant doit migrer.

## Ce que j'ai retenu

C'est la plus grosse révision depuis le lancement. Six propositions (SEP) convergent sur
le même objectif, que chaque requête tienne seule.

Ce qui disparaît. La poignée de main `initialize` / `initialized` et l'en-tête
`Mcp-Session-Id`. La version du protocole, l'identité du client et ses capacités voyagent
maintenant dans `_meta` à chaque appel. Une méthode `server/discover`, facultative, permet
de connaître les capacités à l'avance.

Conséquence pratique : n'importe quelle instance peut traiter n'importe quelle requête,
derrière un simple répartiteur de charge. Un serveur MCP distant devient une charge HTTP
ordinaire, déployable en serverless. Si on a besoin d'état, on le gère soi-même : un outil
renvoie un identifiant, et le modèle le repasse en argument aux appels suivants.

Le reste de la version.

- Requêtes à plusieurs allers-retours (SEP-2322). Elles remplacent les demandes que le
  serveur lançait vers le client, qui exigeaient un flux ouvert. Le serveur répond
  `input_required`, le client rejoue l'appel avec les réponses.
- En-têtes `Mcp-Method` et `Mcp-Name` obligatoires en HTTP, pour router et limiter le
  débit sans lire le corps.
- Les listes d'outils, de prompts et de ressources portent une durée de cache, `ttlMs`.
- Durcissement de l'autorisation, détaillé dans la fiche sur OAuth.
- Cadre formel des extensions. Tasks en sort comme extension officielle.

Ce qui est déprécié : Roots, Sampling et Logging, et le transport HTTP+SSE. Une politique
de dépréciation formelle arrive avec, douze mois minimum avant tout retrait.

Les quatre SDK de premier niveau (TypeScript, Python, Go, C#) supportaient la version le
jour de sa sortie.

Le cycle change aussi. Le blog du protocole a annoncé hier, le 11 novembre, une sortie tous les
six mois à date fixe. La prochaine version est visée pour le 30 mars 2027, sous le nom
`2027-03-30`. Une proposition pas prête passe à la version suivante au lieu de retarder
l'ensemble.

## Pourquoi ça compte pour le groupe

Ça répond à la question de ce qui bouge dans le protocole, et ça date les choses : tout ce
qui a été écrit sur MCP avant juillet 2026 parle d'un protocole avec sessions. Un article
de blog qui explique la poignée de main `initialize` est obsolète.

Pour Marin, Claude Code est un client MCP. La page MCP de Claude Code marque déjà SSE comme
déprécié. Les serveurs configurés dans un `.mcp.json` de projet sont concernés par la
migration.

La date du 30 mars 2027 tombe pendant notre veille. C'est un événement prévisible à
surveiller, ce qui est rare.

## À creuser

La page de changelog de la spécification, pour la liste exacte des changements cassants :
l'annonce en parle sans les énumérer.

Ce qui reste de Sampling et Roots côté Claude, et quand les clients cesseront de les
supporter.
