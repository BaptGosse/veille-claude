# Comparatif des modèles

C'est le tableau que les quatre autres axes viennent chercher quand ils doivent arbitrer.

**Dernière mise à jour : 16 décembre 2026.** Au-delà d'un mois sans mise à jour, ne pas
s'en servir pour décider. Quatre modèles sont sortis entre le 22 septembre et le
9 novembre, le tableau vieillit vite.

Relevé sur `platform.claude.com/docs/en/models/overview`,
`/about-claude/pricing`, `/manage-claude/api-and-data-retention` et
`/about-claude/model-deprecations`.

## Les modèles

| Modèle | Identifiant API | Contexte | Sortie max | Entrée | Sortie | Effort par défaut | Latence | ZDR | Retrait au plus tôt |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Fable 5.2 | `claude-fable-5-2` | 1 M | 128 k | 8 $ | 40 $ | high | modérée | non | 09/11/2027 |
| Mythos 5.2 | `claude-mythos-5-2` | 1 M | 128 k | 8 $ | 40 $ | non relevé | non relevé | non | 09/11/2027 |
| Opus 5.5 | `claude-opus-5-5` | 1 M | 128 k | 4 $ | 20 $ | medium | modérée | oui | 22/09/2027 |
| Sonnet 5.5 | `claude-sonnet-5-5` | 1 M | 128 k | 2 $ | 10 $ | high | rapide | oui | 28/09/2027 |
| Haiku 5.5 | `claude-haiku-5-5` | 1 M | 128 k | 0,10 $ | 0,50 $ | medium | la plus rapide | oui | 07/10/2027 |

Prix par million de tokens. Coupure de connaissances annoncée à juin 2026 pour les quatre
modèles courants. L'effort par défaut est celui de l'API, les applications et Claude Code
n'utilisent pas forcément le même.

Trois choses se lisent dans ce tableau et nulle part ailleurs.

Le contexte et la sortie maximale sont identiques partout. Le choix ne se joue pas là.

L'écart de prix en entrée va de 0,10 à 8 dollars, soit un facteur 80. C'est le seul
critère qui varie vraiment.

La colonne ZDR coûte le haut de gamme. Fable et Mythos imposent trente jours de rétention
et sont exclus du zero data retention sauf autorisation expresse.

**Tranché le 16 décembre.** Au-delà de 100 000 tokens d'invite, Haiku 5.5 coûte 0,50 $ en
entrée et 2,50 $ en sortie, soit cinq fois le tarif de part et d'autre du seuil. La valeur
de 2 $ relevée en novembre était une erreur de lecture. En lot, 0,25 $ et 1,25 $.

**Accès restreint.** Mythos 5.2 n'est pas une option ordinaire. C'est le même modèle que
Fable 5.2 sans certains garde-fous, réservé aux organisations vérifiées par Anthropic.
Il ne se compare pas aux autres, il se demande.

## Où ça tourne

| Modèle | Claude API | Platform on AWS | Bedrock | Google, Anthropic managed | Google managed | Foundry |
| --- | --- | --- | --- | --- | --- | --- |
| Fable 5.2 | oui | oui | oui | oui | oui | chez Anthropic |
| Mythos 5.2 | oui | non listé | non listé | oui | non listé | chez Anthropic |
| Opus 5.5 | oui | oui | oui | oui | oui | Azure et Anthropic |
| Sonnet 5.5 | oui | oui | oui | oui | oui | Azure et Anthropic |
| Haiku 5.5 | oui | oui | oui | oui | oui | Azure et Anthropic |

« non listé » veut dire absent des pages lues le 12 novembre, pas forcément indisponible.
Les modèles Fable et Mythos ne sont pas proposés en mode hébergé sur Azure.

## Qui est responsable de traitement

| Voie | Qui opère l'inférence | Responsable de traitement |
| --- | --- | --- |
| Claude API | Anthropic | Anthropic |
| Claude Platform on AWS | Anthropic | Anthropic |
| Amazon Bedrock | AWS | le fournisseur de cloud |
| Google, Anthropic managed | Anthropic | Anthropic |
| Google managed | Google | le fournisseur de cloud |
| Microsoft Foundry, hébergé sur Azure | Anthropic sur infrastructure Azure | non relevé |
| Microsoft Foundry, hébergé chez Anthropic | Anthropic | non relevé |

C'est la décision qui vient avant le choix du modèle, et c'est une question de contrat
autant que de technique.

## Zone d'exécution

Deux valeurs possibles pour l'`inference geo`, `global` par défaut et `us`. Pas d'Europe.
Le stockage au repos n'accepte que `us`. Forcer les États-Unis coûte 1,1 fois le tarif
standard.

Conclusion révisée le 16 décembre, après avoir lu les pages des deux partenaires.

| Voie | Europe possible ? | Comment | Surcoût |
| --- | --- | --- | --- |
| Claude API, Platform on AWS, Google Anthropic managed | non | `inference_geo` n'accepte que `us` et `global` | 1,1x pour forcer `us` |
| Google managed | oui, zone UE | point d'accès multi-région `eu`, routage vers n'importe quelle région de l'Union | +10 % |
| Amazon Bedrock | oui, région précise | point d'accès régional, ou profil d'inférence EU | +10 % |
| Microsoft Foundry | non | déploiements US Data Zone ou mondial | |

Trois réserves. Les points d'accès régionaux ne servent que Sonnet 4.6 et les modèles
antérieurs, donc pour la gamme actuelle on n'obtient que la zone UE et pas une région
nommée. Les pages décrivent un routage, pas un engagement contractuel, et ne disent rien
du stockage ni des journaux. Et la liste des modèles réellement servis sur l'hôte européen
n'est pas donnée.

Réponse courte pour un arbitrage : c'est possible, mais par un partenaire cloud, pas par
Anthropic, et ce qui n'est pas écrit dans la documentation doit être cherché au contrat.

## Échéances à surveiller

| Modèle | Statut | Date |
| --- | --- | --- |
| `claude-sonnet-4-5-20250929` | retiré côté Anthropic, déprécié sur Bedrock | 30/11/2026 |
| `claude-opus-4-5-20251101` | déprécié le 23/11/2026, remplacé par Opus 5.5 | retrait le 22/01/2027 |
| `claude-opus-4-8` | mode rapide retiré, le modèle reste | 30/11/2026 |

## Ce qui manque encore

Les modèles réellement servis sur l'hôte européen de Google, et les régions Bedrock
modèle par modèle.

Le détail des protocoles d'évaluation, qui est dans les system cards. Tant qu'on ne les a
pas lues, aucun score ne sert à départager deux modèles ici.
