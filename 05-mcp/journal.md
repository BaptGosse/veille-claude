# Journal de veille - MCP

Tenu par Nathan Le Biez. Une entrée par semaine : ce qui est sorti, ce que j'en ai gardé,
la fiche de la semaine et ce qui est parti sur le canal. Les messages eux-mêmes sont
copiés dans `revue/2026-11-12_messages-canal.md`.

Sources de la colonne « nouveautés » : le blog et le dépôt du protocole, le changelog de
Claude Code, les releases des SDK et du registre. Les liens sont dans `sources.md`.

## Semaine du 9 au 15 novembre - premier cycle

Mise en place, en même temps que les autres axes. J'ai relu mes trois questions, qualifié
les sources de premier cercle et écrit cinq fiches de fond sur l'état du protocole.

**Nouveautés relevées**

| Date | Quoi | Gardé ? |
| --- | --- | --- |
| 10/11 | Brouillon d'une extension pour transférer des fichiers entre client et serveur, encore expérimentale | noté, à suivre |
| 11/11 | Le protocole sortira tous les six mois à date fixe. Prochaine version visée le 30 mars 2027 | oui, dans la fiche sur la version 2026-07-28 |
| 12/11 | Claude Code retire son ancien client MCP. Les approbations de serveurs d'un `.mcp.json` doivent correspondre au nom exact | oui, renvoi vers Claude Code |
| 13/11 | Claude Code range les paquets de serveurs `.mcpb` dans le dossier des plugins | non, détail d'installation |

**Fiches** : ce que le protocole expose, ce que change la version 2026-07-28, autorisation
OAuth, ouvrir son SI à un agent, risques d'un serveur tiers.

**Canal** : quatre messages, dont trois adressés à Baptiste, Marin et Quentin.

## Semaine du 16 au 22 novembre

Remplissage de `sources.md` et branchement du flux RSS du blog du protocole dans
`veille.opml`. Ma première question a sa réponse, je la remplace par une question plus
utile pour la suite : comment évaluer un serveur MCP avant de le brancher ?

**Nouveautés relevées**

| Date | Quoi | Gardé ? |
| --- | --- | --- |
| 16/11 | Claude Code explique pourquoi les serveurs s'arrêtent quand un administrateur ajoute un `managed-mcp.json` en cours de session | noté |
| 17/11 | `claude mcp add-json <nom> -` : la configuration d'un serveur se lit sur l'entrée standard, le jeton ne passe plus par la ligne de commande | oui, gardé pour une fiche sur les secrets |
| 19/11 | Extension Events finalisée (SEP-3415) : un agent peut réagir à un événement d'un outil tiers | oui, fiche de la semaine |
| 19/11 | Claude Code : un hook sur un outil MCP peut bloquer l'action si son propre appel échoue | noté, renvoi vers Claude Code |
| 20-21/11 | Registre officiel, versions 1.8.10 et 1.8.11 | non, pas de changement visible côté utilisateur |

**Fiche** : l'extension Events.

**Canal** : un message à Quentin sur les agents déclenchés sans utilisateur.

## Semaine du 23 au 29 novembre

**Nouveautés relevées**

| Date | Quoi | Gardé ? |
| --- | --- | --- |
| 23/11 | Création d'un groupe de travail sur les primitives du cœur du protocole | non, gouvernance |
| 24/11 | MCP a deux ans. Billet de bilan sur le blog | non, pas d'information nouvelle |
| 24/11 | La matrice de support des extensions marque Claude et Claude Code compatibles avec l'extension Skills | oui |
| 25/11 | Claude Code charge les skills servies par un serveur MCP, en bêta | oui, fiche de la semaine |
| 26/11 | Page « release cycle » publiée sur le site du protocole, avec le calendrier de la version de mars | noté dans `surveillance.md` |

**Fiche** : les skills servies par MCP.

**Canal** : un message à Brice sur ce nouveau canal de distribution des skills.

## Semaine du 30 novembre au 6 décembre

Premier relevé de permissions sur des serveurs réels, comme prévu par la préparation pour
chaque serveur tiers.

**Nouveautés relevées**

| Date | Quoi | Gardé ? |
| --- | --- | --- |
| 01/12 | La matrice des extensions commence à noter le support d'Events, client par client | noté, à suivre |
| 03/12 | `claude mcp add --web` ajoute un serveur distant comme connecteur Claude.ai depuis le terminal | noté, renvoi vers Claude Code |
| 03/12 | Le tutoriel d'autorisation précise comment valider un jeton opaque | oui, complète la fiche sur l'autorisation |
| 04/12 | Les hooks de Claude Code reçoivent un champ `built_in` qui signale les serveurs de Claude Desktop, dont certains lancent des commandes | oui, utile pour la grille |

**Fiche** : permissions de deux serveurs de référence, Filesystem et Fetch.

**Canal** : un message à tout le groupe sur l'option qui lève la protection de Fetch.

## Semaine du 7 au 13 décembre

**Nouveautés relevées**

| Date | Quoi | Gardé ? |
| --- | --- | --- |
| 08/12 | SDK TypeScript, version 2.5.0 | noté, pas lu en détail |
| 08/12 | Le mode automatique de Claude Code bloque les actions de navigateur venues d'un serveur MCP quand sa vérification les signale, même si une règle les autorise | oui, renvoi vers Claude Code |
| 09/12 | Connexion OAuth aux serveurs MCP : port local réglable avec `--callback-port` | oui, dans la fiche sur les secrets |
| 11/12 | `claude mcp get` masque les jetons et les variables secrètes | oui, fiche de la semaine |
| 11/12 | Les résultats d'outils MCP de plus de 50 000 caractères sont enregistrés dans un fichier au lieu d'entrer dans le contexte | noté |

**Fiche** : les secrets des serveurs MCP.

**Canal** : un message à Marin sur le changement de `claude mcp get`, qui casse les scripts.

## Bilan chiffré au 13 décembre

Les quatre indicateurs prévus par la préparation.

| Indicateur | Valeur |
| --- | --- |
| Fiches | 9, dont cinq au premier cycle puis une par semaine |
| Sources de premier cercle | 13 sur 19 suivies |
| Questions de départ répondues | 2 sur 3, la troisième en partie ; une question ajoutée le 19/11, en cours |
| Renvois vers un autre axe | 9 fiches sur 9 |
