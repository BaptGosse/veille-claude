# Synthèse - MCP

Complétée au fil de l'eau, une page à la fin. Ce qui est écrit ici a été recoupé.

Dernière mise à jour : 11 décembre 2026. Appuyée sur neuf fiches, du 12 novembre au
11 décembre. Le détail semaine par semaine est dans `journal.md`.

## Ce qu'on sait aujourd'hui

**Le protocole est petit, l'autorisation ne l'est pas.** Un serveur expose trois
primitives, outils, ressources et prompts, sur deux transports, stdio en local et
Streamable HTTP à distance. Avec le SDK Python 2.0, un outil tient en une fonction
décorée. Tout le poids est dans l'accès.

**Depuis juillet, MCP n'a plus de sessions.** La version 2026-07-28 supprime la poignée de
main `initialize` et l'identifiant de session. Chaque requête se suffit à elle-même. Tout
ce qui a été écrit sur MCP avant cette date décrit un autre protocole.

**L'autorisation, c'est OAuth 2.1, et seulement en HTTP.** Le serveur MCP est un serveur
de ressources. Il ne doit accepter que des jetons émis pour lui, et ne jamais les relayer.
Un serveur local en stdio n'a aucune autorisation au sens du protocole : il tourne avec
les droits de l'utilisateur et les secrets de son environnement.

**Une entreprise a trois leviers pour ouvrir son SI.** L'IdP qui décide qui accède à quel
serveur, avec l'extension EMA, disponible dans Claude depuis le 24 août. La configuration
imposée aux postes, avec `managedMcpServers` dans Claude Code. Et la liste des outils
autorisés, avec les listes blanches du connecteur API.

**Le connecteur MCP de l'API a des limites qui tranchent.** Serveurs distants en HTTPS
uniquement, outils seulement, OAuth à la charge de l'appelant, et pas de couverture ZDR.

**Pour un serveur local, le périmètre se lit dans la configuration.** Le relevé sur les
serveurs Filesystem et Fetch le montre : les dossiers autorisés et les protections réseau
se règlent par arguments, et une option suffit à les lever. Les annotations d'un outil
(« lecture seule », « destructeur ») sont des déclarations, pas des garanties.

**Les secrets sont le point faible pratique.** Un serveur local reçoit ses clés par
variables d'environnement. Le guide de sécurité du protocole demande un secret par serveur
et aucun secret durable en clair dans un fichier de configuration.

## Ce qui a changé depuis le début de la veille

| Semaine | Ce qui a bougé |
| --- | --- |
| 9-15 nov. | le protocole passe à une version tous les six mois, prochaine le 30 mars 2027 |
| 16-22 nov. | extension Events finale : un agent peut réagir sans utilisateur présent |
| 23-29 nov. | Claude Code charge les skills servies par un serveur MCP, en bêta |
| 30 nov.-6 déc. | les hooks de Claude Code distinguent les serveurs intégrés à Claude Desktop |
| 7-13 déc. | Claude Code masque les secrets des serveurs dans `claude mcp get` |

La tendance des cinq semaines : le protocole s'étend par des extensions (Events, Skills,
Tasks) plutôt que par son cœur, et Claude Code resserre la gestion des permissions et des
secrets presque chaque semaine.

## Ce qui reste ouvert

**Une grille d'évaluation des serveurs.** Les critères se dessinent : origine et version
figée, local ou distant, outils qui modifient, protections par défaut, options qui les
lèvent, secrets demandés. Reste à l'appliquer à un serveur distant.

**Les agents déclenchés par des événements.** Events ouvre un cas que l'autorisation
actuelle ne couvre pas bien : qui valide une action quand personne n'est là ?

**Le registre officiel.** Sa page ne dit rien de la vérification des éditeurs.

**Le serveur minimal.** Le livrable de l'axe, à écrire. Le tutoriel officiel donne le
squelette, la difficulté sera de l'exposer en HTTP avec une autorisation propre.
