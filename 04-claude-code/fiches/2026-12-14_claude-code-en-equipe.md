---
date: 2026-12-14
axe: equipe
source: https://code.claude.com/docs/en/changelog
type: primaire
fiabilite: a-confirmer
tags: [equipe, cli]
lien-autre-partie:
---

## En une phrase

Plusieurs nouveautés de novembre servent à cadrer l'usage de Claude Code par une organisation entière, pas seulement par un développeur seul.

## Ce que j'ai retenu

- 02/11, version 2.1.317 : la passerelle « Claude apps gateway » gagne des budgets partagés par groupe et un mode de politique en couches (`managed.policy_mode: layered`).
- 20/11, version 2.1.330 : après `claude auth login`, Claude Code peut se connecter à une organisation gérée dans l'Enterprise Admin Console et applique ses réglages (fournisseur cloud ou passerelle compris).
- 30/11, version 2.1.333 : `/code-review` suit le fichier `REVIEW.md` à la racine de la branche par défaut du dépôt, donc les revues locales suivent les règles de l'équipe.

## Pourquoi ça compte pour le groupe

Répond en partie à ma première question (individuel vers équipe) : réglages imposés par l'organisation, budgets, règles de revue versionnées dans le dépôt.

## À creuser

Si les réglages de l'organisation peuvent être contournés par un développeur, et comment on mesure le gain pour une équipe (ma deuxième question, encore sans réponse).
