---
date: 2026-11-19
axe: specification
source: https://modelcontextprotocol.io/seps/3415-events-extension
type: primaire
fiabilite: haute
tags: [specification, integration]
lien-autre-partie: agents
---

## En une phrase

L'extension Events, finalisée le 19 novembre, permet à un agent de réagir à ce qui se passe
dans un outil de l'entreprise sans que personne ne lui demande : MCP n'est plus seulement
« on demande, le serveur répond ».

## Ce que j'ai retenu

Le problème de départ. MCP est piloté par la requête : un utilisateur ou un modèle demande,
un serveur répond. Un agent qui devrait réagir à un nouvel email, un push sur un dépôt ou
un incident de production n'avait que deux solutions, interroger en boucle ou garder une
connexion ouverte. Les notifications existantes ne suffisent pas : elles ne portent pas de
paramètres, exigent une connexion vivante et ne se rattrapent pas après une coupure.

Ce que définit l'extension (`io.modelcontextprotocol/events`, SEP-3415, statut Final).

- Le serveur liste ses types d'événements avec `events/list`. Chacun a un nom, un schéma
  pour les arguments d'abonnement et un schéma pour le contenu.
- Trois modes de livraison, aucun obligatoire : interrogation (`events/poll`), flux
  (`events/stream`) et webhook (`events/subscribe`), où le serveur envoie des requêtes
  signées vers une URL `https` du client.
- C'est le client qui tient la liste des abonnements.

Les deux phrases qui comptent pour la sécurité : l'autorisation est la même que pour les
outils, et le contenu d'un événement est une donnée non fiable, comme un résultat d'outil.

L'extension n'existe que pour la version 2026-07-28 et suivantes. Elle est publiée en bêta
dans le dépôt `ext-events`, et portée par le groupe de travail Tasks and Events, formé en
octobre.

## Pourquoi ça compte pour le groupe

C'est le cas que la feuille de route d'août annonçait : un agent qui agit sans personne
devant l'écran. Pour Quentin, ça change la question du contrôle. Un agent déclenché par un
événement n'a pas d'utilisateur à qui demander une validation au moment où il agit.

Pour ma troisième question, c'est un risque nouveau. Un webhook suppose que le client expose
une URL publique, et un événement venu d'un outil tiers peut contenir une injection de
prompt. Une entreprise qui ouvre son SI devra décider quels événements ont le droit de
déclencher un agent.

## À creuser

Quels clients supportent Events. La matrice de support des extensions sur le site du
protocole commence à le noter, client par client.

Comment la signature des webhooks est vérifiée côté client.
