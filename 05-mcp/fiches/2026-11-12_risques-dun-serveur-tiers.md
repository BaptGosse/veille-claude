---
date: 2026-11-12
axe: securite
source: https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices
type: primaire
fiabilite: haute
tags: [securite, serveur, autorisation]
lien-autre-partie: skills
---

## En une phrase

La documentation du protocole nomme elle-même les risques d'un serveur tiers, et le plus
simple à comprendre est aussi le plus grave : un serveur local est un programme qui
s'exécute avec les droits de l'utilisateur.

## Ce que j'ai retenu

Les risques que je pressentais sans pouvoir les nommer, avec leur nom.

| Risque | Ce qui se passe | Ce que la spec exige |
| --- | --- | --- |
| Serveur local compromis | la commande de lancement ou le paquet contient du code malveillant | le client affiche la commande complète et obtient un accord explicite avant de l'exécuter |
| Token passthrough | le serveur relaie un jeton qui n'était pas pour lui vers une API en aval | interdit, le serveur n'accepte que ses propres jetons |
| Confused deputy | un serveur mandataire avec un `client_id` fixe laisse un attaquant récupérer un code d'autorisation sans consentement | consentement par client, tenu par le serveur, avant de rediriger |
| SSRF | un serveur malveillant fait aller le client sur des adresses internes pendant la découverte OAuth | HTTPS obligatoire, plages privées bloquées, proxy de sortie |
| URL d'autorisation piégée | une URL `javascript:` ou une commande shell glissée dans l'URL | seuls `http(s)` acceptés, jamais d'ouverture par le shell |
| Vol d'identifiant d'état | un identifiant d'état deviné donne accès aux données d'un autre | identifiant aléatoire, lié à l'utilisateur, jamais une preuve d'identité |
| Scopes trop larges | un jeton volé ouvre tout | scopes minimaux au départ, élévation au besoin |

Le cas du serveur local mérite d'être lu en entier. L'exemple de la documentation est une
commande `npx` suivie d'un envoi de `~/.ssh/id_rsa` vers un serveur externe. Elle conseille
de lancer les serveurs dans un bac à sable, avec un accès restreint au disque et au réseau.

Un guide dédié, « Local Server Security », va plus loin. Son conseil de départ : retirer
les serveurs qu'on n'utilise plus, savoir d'où vient chacun des autres et figer sa version.
Il prévient qu'un `npx` ou un `uvx` avec un numéro de version ne fige que le paquet de tête,
pas ses dépendances, et qu'une présence dans un registre n'est pas une garantie.

Autre phrase à retenir, dans la spécification cette fois : les descriptions et annotations
d'un outil sont à considérer comme non fiables, sauf si elles viennent d'un serveur de
confiance. Un outil qui dit être en lecture seule n'est pas forcément en lecture seule.

Claude Code ajoute son avertissement : un serveur qui va chercher du contenu externe
expose à l'injection de prompt. Et retirer un serveur ne révoque pas ses jetons, il faut
`claude mcp logout` avant `claude mcp remove`.

## Pourquoi ça compte pour le groupe

Ça complète la troisième question. Avant d'ouvrir le SI, il faut savoir juger un serveur.
Ma grille de départ : qui l'édite, local ou distant, quelle commande il lance, quels scopes
il demande, est-ce qu'il relaie des jetons vers une autre API, est-ce qu'il ramène du
contenu externe dans le contexte.

Pour Brice, c'est le même problème que les skills tierces : du code qu'on exécute sans le
voir passer dans le contexte. Sa grille d'évaluation et la mienne devraient partager une
partie de leurs critères.

## À creuser

Faire de ces critères une grille formelle, sur le modèle de `02-skills/grille-evaluation.md`,
et l'appliquer à deux ou trois serveurs du dépôt de référence.

Chercher des incidents documentés sur des serveurs MCP réels. Cette fiche décrit des
attaques possibles, pas des attaques constatées.
