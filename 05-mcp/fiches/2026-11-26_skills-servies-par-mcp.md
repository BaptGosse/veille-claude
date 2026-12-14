---
date: 2026-11-26
axe: integration
source: https://modelcontextprotocol.io/seps/2640-skills-extension
type: primaire
fiabilite: haute
tags: [integration, specification, securite]
lien-autre-partie: skills
---

## En une phrase

Depuis le 25 novembre, Claude Code charge les skills que lui envoie un serveur MCP : une
skill peut maintenant arriver par un connecteur, sans que personne l'ait installée à la
main.

## Ce que j'ai retenu

La norme existait déjà. L'extension Skills (SEP-2640, identifiant
`io.modelcontextprotocol/skills`) est finale depuis le 11 septembre. Elle sert des Agent
Skills, au format défini par agentskills.io, à travers la primitive Resources. Chaque
fichier d'une skill devient une ressource à l'adresse `skill://<chemin-de-la-skill>/<fichier>`.
Deux méthodes : `skills/list` pour lister, `skills/get` pour obtenir une skill par son
adresse.

Les raisons données par la proposition : un serveur et la skill qui apprend à s'en servir
étaient distribués séparément, et les instructions de serveur sont limitées en taille. Une
skill peut être bien plus longue, et ne se charge que quand la tâche le demande.

Ce qui est nouveau cette semaine, c'est l'implémentation.

- Le 24 novembre, la matrice de support du site du protocole marque Claude et Claude Code
  comme compatibles.
- Le 25 novembre, Claude Code ajoute « skills from MCP servers » en bêta. Elles
  apparaissent dans le menu `/` sous la forme `serveur:skill`, ce qui évite les conflits de
  nom avec les skills locales.

Un détail de septembre prend son sens : Claude Code n'affiche aucune skill d'un serveur
nommé `anthropic-skills` ou `claude-ai`. Un serveur tiers ne peut donc pas se faire passer
pour une source Anthropic par son nom.

## Pourquoi ça compte pour le groupe

Pour Brice, c'est un nouveau canal de distribution. Sa grille d'évaluation suppose qu'on
installe une skill en connaissance de cause. Là, elle arrive avec le serveur. Juger le
serveur, c'est maintenant aussi juger les skills qu'il sert.

Pour moi, c'est un argument de plus pour la grille d'évaluation des serveurs : un serveur
ne fournit plus seulement des outils, il peut fournir des instructions que l'agent suivra.
Les instructions d'une skill sont du texte que le modèle lit, donc une surface d'injection
de prompt.

## À creuser

Si une organisation peut bloquer les skills d'un serveur sans bloquer ses outils.

Comment Claude.ai affiche ces skills, la matrice dit « compatible » sans détailler.
