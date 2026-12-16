---
date: 2026-12-16
axe: versions
source: https://platform.claude.com/docs/en/about-claude/model-deprecations
type: primaire
fiabilite: haute
tags: [version]
lien-autre-partie: claude-code
---

## En une phrase

Le retrait annoncé a bien eu lieu le 30 novembre, et une nouvelle échéance est tombée
depuis, Opus 4.5 part le 22 janvier 2027.

## Ce que j'ai retenu

Sonnet 4.5 est retiré. Les notes de version du 30 novembre l'écrivent sans détour, les
deux identifiants sont concernés, l'exact et l'alias. La page des dépréciations précise
qu'il reste disponible en modèle déprécié sur Amazon Bedrock, ce qui est une nuance utile :
un retrait côté Anthropic n'est pas un retrait partout.

Nouvelle dépréciation annoncée le 23 novembre, que je n'aurais pas vue sans ce passage :
Opus 4.5 et son alias sont dépréciés, retrait au 22 janvier 2027, remplacement par
Opus 5.5. Cinq semaines de préavis au moment où j'écris.

Un troisième point, plus discret et absent de la page des dépréciations : le 30 novembre,
le mode rapide a été retiré pour Opus 4.8. Le modèle reste disponible, c'est une
fonctionnalité qui disparaît. Ce genre de retrait ne passe pas par la page des
dépréciations, il faut lire les notes de version.

## Pourquoi ça compte pour le groupe

Ma fiche du 12 novembre annonçait ce retrait et donnait dix-huit jours. C'est la première
fois que la veille produit une prédiction datée qui se vérifie, et c'est à mon avis la
meilleure preuve qu'on puisse montrer : l'information était disponible six semaines avant,
sur une page que personne ne regarde, et elle s'est réalisée à la date dite.

La conséquence pratique est la même pour Opus 4.5. Il reste cinq semaines, et un service
qui appelle encore cet identifiant cessera de fonctionner le 22 janvier.

Pour l'axe Claude Code, le retrait du mode rapide sur Opus 4.8 est à connaître : c'est une
option qui disparaît sans que le modèle bouge.

## À creuser

Vérifier si un identifiant daté traîne encore quelque part dans nos projets. La règle que
je maintiens : un identifiant de modèle se range dans la configuration, pas dans le code,
sinon la migration se fait à la main et en urgence.
