# Sources suivies - MCP

Tenu par Nathan Le Biez. Toutes les URL ci-dessous ont été ouvertes et vérifiées.

## Questions de départ

| Question | État au 13/12/2026 |
| --- | --- |
| Comment un serveur est-il construit, et que le protocole expose-t-il exactement ? | répondue le 12/11, remplacée le 19/11 |
| Comment se gèrent l'authentification et les autorisations ? | répondue, OAuth 2.1 en HTTP, rien en stdio, jetons liés au serveur |
| À quelles conditions une entreprise peut-elle ouvrir son système d'information à un agent ? | répondue en partie, trois leviers identifiés, la question des secrets ajoutée le 11/12 |
| Comment évaluer un serveur MCP avant de le brancher ? (ajoutée le 19/11) | en cours, premier relevé sur deux serveurs de référence le 03/12 |

## Premier cercle

| Source | URL | Flux | Dernière consultation |
| --- | --- | --- | --- |
| Spécification, version courante | https://modelcontextprotocol.io/specification/latest | aucun, surveillance de page | 11/12/2026 |
| Autorisation | https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization | aucun | 03/12/2026 |
| Bonnes pratiques de sécurité | https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices | aucun | 12/11/2026 |
| Sécurité des serveurs locaux | https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security | aucun | 11/12/2026 |
| Propositions de modification (SEP) | https://modelcontextprotocol.io/seps | aucun, surveillance de page | 26/11/2026 |
| Feuille de route et cycle de sortie | https://modelcontextprotocol.io/development/roadmap | aucun, surveillance de page | 26/11/2026 |
| Blog du protocole | https://blog.modelcontextprotocol.io/ | RSS, `index.xml` | 11/12/2026 |
| Serveurs de référence | https://github.com/modelcontextprotocol/servers | Atom des releases | 03/12/2026 |
| SDK Python et TypeScript | https://github.com/modelcontextprotocol/python-sdk et https://github.com/modelcontextprotocol/typescript-sdk | Atom des releases | 11/12/2026 |
| Registre officiel | https://registry.modelcontextprotocol.io/ | Atom des releases du dépôt `registry` | 11/12/2026 |
| Connecteur MCP de l'API Claude | https://platform.claude.com/docs/en/agents-and-tools/mcp-connector | aucun, surveillance de page | 12/11/2026 |
| MCP dans Claude Code | https://code.claude.com/docs/en/mcp | aucun | 12/11/2026 |
| Changelog de Claude Code | https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md | Atom des releases | 11/12/2026 |

Le blog du protocole est le seul site de premier cercle qui ait un flux. Les dépôts GitHub
passent par leurs flux Atom de releases, comme prévu dans la préparation. Le changelog de
Claude Code est la source la plus productive pour savoir ce que Claude supporte vraiment :
il bouge presque chaque jour.

## Deuxième cercle

| Source | URL | Flux | Dernière consultation |
| --- | --- | --- | --- |
| MCP 2026-07-28 dans Claude | https://claude.com/blog/bringing-mcp-2026-07-28-to-claude | aucun | 12/11/2026 |
| Autorisation gérée par l'entreprise dans Claude | https://claude.com/blog/enterprise-managed-auth | aucun | 12/11/2026 |
| Don de MCP à l'Agentic AI Foundation | https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation | aucun | 12/11/2026 |
| The New Stack | https://thenewstack.io/ | à brancher | 12/11/2026 |

Les deux billets Claude sont de deuxième cercle : l'éditeur parle de ses propres produits.

## Troisième cercle

| Source | URL | Dernière consultation |
| --- | --- | --- |
| Hacker News | https://news.ycombinator.com/ | 11/12/2026 |
| Articles de fournisseurs d'identité (WorkOS) sur EMA | https://workos.com/blog/enterprise-managed-auth-ga-mcp-server-builders | 12/11/2026 |

Rien du troisième cercle n'est entré dans une fiche sans confirmation au premier cercle.

## À lire, pas encore ouvert

- La page de l'extension Tasks et sa matrice de support.
- Le brouillon de l'extension de transfert de fichiers (`experimental-ext-file-uploads`).
- Les notes de version du SDK TypeScript 2.5.0.
- `headersHelper` dans la documentation de Claude Code.

## Tags de l'axe

`specification`, `serveur`, `autorisation`, `securite`, `integration`

## Sources écartées

Les tutoriels de blog antérieurs à juillet 2026. Ils décrivent la poignée de main
`initialize` et les sessions, qui n'existent plus dans la version courante.
