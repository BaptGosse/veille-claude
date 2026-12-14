---
date: 2026-11-12
axe: integration
source: https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization
type: primaire
fiabilite: haute
tags: [integration, autorisation, securite]
lien-autre-partie: modeles
---

## En une phrase

Pour ouvrir son système d'information à Claude par MCP, une entreprise a trois leviers,
l'IdP qui décide qui accède à quel serveur, la configuration imposée aux postes, et la
liste des outils autorisés, mais le connecteur de l'API impose un serveur exposé sur
internet.

## Ce que j'ai retenu

**Le contrôle central par l'IdP.** L'extension Enterprise-Managed Authorization est stable
depuis le 18 juin 2026. Au lieu que chaque salarié autorise chaque serveur, l'équipe
informatique définit la politique une fois dans le fournisseur d'identité, et les postes se
connectent sans écran de consentement. Le mécanisme technique est un échange de jeton
(ID-JAG). Anthropic l'a implémentée dans Claude, Claude Code et Cowork, avec Okta comme
premier IdP, et l'a rendue disponible pour les offres Team et Enterprise le 24 août.

**La configuration imposée, côté Claude Code.** Trois portées : locale, projet (fichier
`.mcp.json` versionné), utilisateur. Les serveurs d'un `.mcp.json` demandent une
approbation en session interactive, mais sont chargés sans demande en `claude -p`, dans le
SDK et dans les sessions cloud. Un réglage géré, `managedMcpServers`, passe devant toutes
les autres sources, et un serveur bloqué par la politique apparaît comme
« Blocked by enterprise managed policy ».

**La liste des outils, côté API.** Le connecteur MCP de l'API Messages est en bêta. Il
permet une liste blanche (tout désactiver puis activer outil par outil) ou une liste noire,
conseillée pour un assistant en lecture seule.

Les contraintes du connecteur API sont à lire avant toute décision.

- Serveurs distants uniquement, URL en `https://`. « Local STDIO servers cannot be
  connected directly. »
- Seuls les appels d'outils sont supportés, ni ressources ni prompts.
- C'est l'appelant qui gère le flux OAuth et rafraîchit le jeton.
- « The MCP connector is not covered by ZDR arrangements. » Les définitions d'outils et
  les résultats suivent la rétention standard.

Côté agents gérés, les outils MCP sont par défaut en `always_ask`, contrairement aux outils
natifs de l'agent (fiche de Quentin sur le confinement).

## Pourquoi ça compte pour le groupe

C'est ma troisième question. La réponse tient en trois conditions : un IdP qui porte la
politique d'accès, des postes dont la configuration MCP est imposée et pas laissée à
chacun, et des serveurs qui n'exposent que les outils nécessaires.

Le point dur est l'hébergement. Par l'API, un serveur MCP doit être joignable publiquement
en HTTPS. Une entreprise qui veut garder un outil interne derrière son pare-feu doit
passer par un client local (Claude Code, le SDK) ou exposer une passerelle.

Pour Baptiste : le connecteur MCP est hors ZDR, comme les skills. Les résultats d'outils
peuvent contenir des données métier, et ils sont conservés. Une ligne de plus pour le
tableau des conditions de déploiement.

Pour Marin : `managedMcpServers` et le chargement sans approbation en `claude -p`
concernent directement l'usage en intégration continue.

## À creuser

La suite de la page MCP de Claude Code, tronquée à la lecture : `allowedMcpServers`,
`deniedMcpServers`, chemins du fichier géré, limite de taille des sorties.

Le registre officiel des serveurs, `registry.modelcontextprotocol.io`, dont la page ne dit
rien sur la vérification des éditeurs.
