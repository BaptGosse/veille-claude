---
date: 2026-11-12
axe: autorisation
source: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
type: primaire
fiabilite: haute
tags: [autorisation, securite, specification]
lien-autre-partie: agents
---

## En une phrase

L'autorisation MCP, c'est OAuth 2.1 : le serveur MCP est un serveur de ressources, il ne
doit accepter que des jetons émis pour lui, et rien ne s'applique aux serveurs locaux en
stdio.

## Ce que j'ai retenu

L'autorisation est optionnelle. Quand elle existe, elle ne vise que les transports HTTP.
Un serveur en stdio récupère ses identifiants dans l'environnement, la spécification lui
dit explicitement de ne pas suivre ce chapitre.

Les rôles reprennent ceux d'OAuth. Le serveur MCP est un serveur de ressources, le client
MCP est un client OAuth, et le serveur d'autorisation est à part, souvent l'IdP de
l'entreprise.

Le déroulé.

1. Le client appelle sans jeton, le serveur répond 401 avec un en-tête `WWW-Authenticate`
   qui pointe vers ses métadonnées (RFC 9728, obligatoire côté serveur).
2. Le client y trouve le serveur d'autorisation et lit ses métadonnées.
3. Il s'enregistre, par ordre de préférence : document de métadonnées client (CIMD), où
   son `client_id` est une URL HTTPS, ou identifiant préenregistré, ou enregistrement
   dynamique (DCR). DCR est déprécié depuis juillet.
4. PKCE, paramètre `resource` qui nomme le serveur MCP visé (RFC 8707, obligatoire), et
   vérification de l'émetteur `iss` au retour (RFC 9207).
5. Le jeton part dans l'en-tête `Authorization` de chaque requête, jamais dans l'URL.

Les trois règles qui comptent pour la sécurité. Le serveur doit vérifier que le jeton a
été émis pour lui. Il ne doit accepter ni faire transiter aucun autre jeton : le token
passthrough est interdit. Et le client ne doit envoyer au serveur que des jetons émis par
le serveur d'autorisation de ce serveur.

Les scopes se demandent au plus juste. Le 401 peut indiquer les scopes nécessaires, et un
403 `insufficient_scope` en cours de route déclenche une élévation : le client redemande
un jeton avec l'union des anciens scopes et des nouveaux.

Ce que la version 2026-07-28 a ajouté : la vérification `iss` contre les attaques de
mélange entre serveurs d'autorisation, des identifiants client liés à l'émetteur qui les a
créés, et la dépréciation de DCR au profit de CIMD.

## Pourquoi ça compte pour le groupe

C'est ma deuxième question. La réponse est que MCP n'invente rien côté sécurité, il
sélectionne une partie d'OAuth 2.1 et de ses RFC. Quelqu'un qui connaît OAuth sait déjà
lire 80 % du chapitre.

La limite est nette : un serveur local en stdio n'a aucune autorisation au sens du
protocole. Il tourne avec les droits de l'utilisateur, avec les secrets qu'on lui a passés
en variables d'environnement.

Pour Quentin, la feuille de route d'août le dit clairement : l'autorisation MCP suppose
une personne devant un navigateur au moment du consentement. Un agent qui travaille seul,
ou un sous-agent qui devrait avoir moins de droits que son parent, n'est pas encore prévu.
C'est un groupe de travail qui se forme.

## À creuser

La page des considérations de sécurité de l'autorisation, en particulier les redirections
`localhost` des clients en ligne de commande.

DPoP, qui lierait le jeton au client qui le présente. Prévu par la feuille de route, pas
encore spécifié.
