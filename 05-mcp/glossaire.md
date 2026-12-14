# Glossaire - MCP

Un terme par entrée, avec la source où on l'a rencontré. Les termes qui servent à tout
le groupe remontent dans `03-agents/glossaire.md`, qui fait référence.

**CIMD, Client ID Metadata Document** - un document JSON publié en HTTPS, dont l'URL sert
de `client_id`. Mode d'enregistrement préféré d'un client MCP depuis juillet 2026.
Spécification, autorisation.

**Client** - le connecteur, à l'intérieur de l'hôte, qui parle à un serveur MCP. Un client
par serveur. Spécification.

**Confused deputy** - un serveur mandataire trompé pour agir avec des droits qui ne sont
pas ceux du demandeur. Bonnes pratiques de sécurité.

**DCR, Dynamic Client Registration** - enregistrement d'un client à la volée (RFC 7591).
Déprécié depuis la version 2026-07-28. Spécification, autorisation.

**EMA, Enterprise-Managed Authorization** - extension qui fait de l'IdP de l'entreprise le
décideur de l'accès aux serveurs MCP. Stable depuis le 18 juin 2026. Extensions.

**Elicitation** - le serveur demande une information à l'utilisateur. Seule primitive côté
client qui n'est pas dépréciée. Spécification.

**Events** - extension qui permet à un client de s'abonner aux événements d'un outil tiers
(message, push, incident) et à un agent d'y réagir sans utilisateur présent. Finale le
19 novembre 2026. SEP-3415.

**Extension** - fonctionnalité optionnelle hors du cœur du protocole, activée seulement si
client et serveur la déclarent. Quatre stades depuis octobre 2026 : expérimental, bêta,
stable, intégré au cœur. Exemples : Tasks, MCP Apps, EMA, Skills, Events. SEP-3392.

**Hôte** - l'application qui embarque le modèle et les clients MCP, par exemple Claude ou
Claude Code. Spécification.

**Prompt** - primitive serveur, un modèle de message déclenché par l'utilisateur.
Spécification.

**Resource** - primitive serveur, une donnée à lire, comme un fichier. Spécification.

**Resource indicator** - le paramètre `resource` (RFC 8707) qui nomme le serveur MCP pour
lequel on demande un jeton. Obligatoire côté client. Spécification, autorisation.

**Skills (extension)** - sert des Agent Skills par un serveur MCP, chaque fichier étant une
ressource `skill://`. Supportée par Claude Code en bêta depuis le 25 novembre 2026. SEP-2640.

**SEP, Specification Enhancement Proposal** - proposition de modification de la
spécification. Spécification, gouvernance.

**Serveur MCP** - le service qui expose outils, ressources et prompts. Local en stdio ou
distant en HTTP. Spécification.

**stdio** - transport local, le serveur tourne en sous-processus et échange par l'entrée et
la sortie standard. Aucune autorisation au sens du protocole. Spécification.

**Streamable HTTP** - transport distant de référence. L'ancien HTTP+SSE est déprécié.
Spécification.

**Tasks** - extension pour les opérations longues : le serveur rend un identifiant de tâche
et le client récupère le résultat plus tard. Claude Code passe ces appels en arrière-plan.
Extensions.

**Token passthrough** - relayer vers une API en aval un jeton qui n'a pas été émis pour le
serveur MCP. Interdit. Bonnes pratiques de sécurité.

**Tool** - primitive serveur, une fonction que le modèle peut appeler. La seule supportée
par le connecteur MCP de l'API Claude. Spécification.
