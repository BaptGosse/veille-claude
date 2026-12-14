---
date: 2026-12-03
axe: securite
source: https://github.com/modelcontextprotocol/servers
type: primaire
fiabilite: haute
tags: [serveur, securite, autorisation]
lien-autre-partie: claude-code
---

## En une phrase

J'ai relevé les permissions de deux serveurs de référence, Filesystem et Fetch : tous deux
s'exécutent en local avec les droits de l'utilisateur, et c'est leur configuration, pas le
protocole, qui limite ce qu'ils peuvent toucher.

## Ce que j'ai retenu

Comme prévu dans la préparation, chaque fiche sur un serveur note les permissions qu'il
réclame.

| | Filesystem | Fetch |
| --- | --- | --- |
| Paquet | `@modelcontextprotocol/server-filesystem` (npm) | `mcp-server-fetch` (Python) |
| Transport | stdio, en local | stdio, en local |
| Ce qu'il touche | les fichiers des dossiers autorisés | n'importe quelle URL |
| Outils qui modifient | `write_file`, `edit_file`, `move_file`, `append_file`, `create_directory`, `copy_file` | aucun |
| Outils marqués destructeurs | `write_file`, `edit_file`, `move_file` | aucun |
| Garde-fou principal | liste des dossiers autorisés passée en ligne de commande | refus des adresses privées et de `169.254.169.254` |
| Mode restreint | `--read-only`, ou `--read-only-dir <dossier>` | respect du `robots.txt` pour les appels du modèle |
| Sans configuration | sans dossier en argument, il refuse tous les appels d'outils | adresses privées refusées par défaut |
| Ce qui lève le garde-fou | ajouter un dossier large comme `~` en argument | `--allow-private-ips` |

Trois constats.

**Le périmètre est dans la commande de lancement.** Pour Filesystem, les dossiers autorisés
se passent en arguments. Avec la version 2026-07-28 du protocole, Roots n'existe plus, la
ligne de commande est donc la seule liste. Celui qui écrit la configuration décide de tout.

**Les annotations aident mais ne protègent pas.** Filesystem annote chacun de ses outils
(`readOnlyHint`, `destructiveHint`). C'est utile pour un client qui demande une validation
avant une action destructrice. Mais la spécification dit qu'une annotation venant d'un
serveur non fiable ne vaut rien : c'est une déclaration, pas une garantie.

**Fetch est un cas d'école de SSRF.** Un serveur qui va chercher des URL à la demande du
modèle pourrait atteindre le réseau interne de l'entreprise. Fetch le bloque par défaut,
redirections comprises, et documente lui-même le risque. L'option qui lève le blocage
existe : il faut vérifier qu'elle n'est pas dans la configuration.

## Pourquoi ça compte pour le groupe

Ça répond en partie à ma troisième question : pour un serveur local, les conditions
d'ouverture se lisent dans sa configuration. Ma grille commence à prendre forme : origine
et version figée, local ou distant, outils qui modifient, garde-fous par défaut, options qui
les lèvent.

Pour Marin, une limite pratique : depuis fin septembre, `claude mcp get` masque la
commande, les arguments et l'environnement des serveurs locaux fournis par un plugin. Pour
faire ce relevé sur un serveur de plugin, il faut donc lire les fichiers du plugin
lui-même, pas la sortie de Claude Code.

## À creuser

Faire le même relevé sur un serveur distant, où l'autorisation passe par OAuth et des
scopes, et pas par des arguments.
