---
date: 2026-12-16
axe: hebergement
source: https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed
type: primaire
fiabilite: haute
tags: [hebergement, tarification]
lien-autre-partie: mcp
---

## En une phrase

Ma réponse de novembre était trop courte : l'Europe n'existe toujours pas côté Anthropic,
mais elle existe chez les deux partenaires cloud, à dix pour cent de plus et sans
engagement écrit.

## Ce que j'ai retenu

Côté Anthropic, rien n'a bougé. Les valeurs disponibles restent `us` et `global`, et le
stockage au repos n'accepte toujours que `us`.

Ce que je n'avais pas lu en novembre, ce sont les deux pages des partenaires.

Chez Google, la voie Google managed propose un point d'accès multi-région avec la valeur
`eu`. La page est claire sur ce que ça fait : les requêtes partent vers n'importe quelle
région de l'Union européenne. C'est présenté comme une réponse à un besoin de résidence
des données sur une zone large.

Chez Amazon, Bedrock liste des régions européennes nommées, et définit le point d'accès
régional comme résolvant vers la seule région demandée, explicitement pour les exigences
de résidence des données. Il existe aussi des profils d'inférence par zone, dont un pour
l'Europe.

La page de résidence des données d'Anthropic ajoute une précision que j'avais manquée :
sur ces deux voies, la région est déterminée par l'adresse du point d'accès ou par le
profil d'inférence, et le réglage d'Anthropic ne s'applique pas.

Trois réserves, et elles comptent.

Le surcoût. Les points d'accès multi-région et régionaux coûtent dix pour cent de plus que
le point d'accès mondial. C'est le même ordre que le supplément d'Anthropic pour forcer
les États-Unis.

La restriction sur les modèles récents. La page Google est explicite : les points d'accès
régionaux ne servent que Sonnet 4.6 et les modèles antérieurs, et pour les modèles plus
récents il faut passer par le mondial ou le multi-région. Donc pour la gamme actuelle, on
n'a pas une région précise, on a l'Union européenne comme zone.

L'absence d'engagement. La page décrit un routage, pas une garantie. Elle ne dit rien du
stockage ni des journaux, et je n'ai trouvé aucun engagement contractuel. Quelle liste de
modèles est réellement servie sur l'hôte européen n'est pas donnée non plus.

## Pourquoi ça compte pour le groupe

C'était ma question la plus importante et je l'avais mal refermée. En novembre j'ai écrit
« non » parce que je n'avais regardé que la documentation d'Anthropic. La bonne réponse
est « pas par Anthropic, mais par ses partenaires, à certaines conditions ».

C'est une leçon de méthode plus que de technique. J'avais conclu à partir d'un périmètre
de lecture, pas à partir du sujet. Les deux pistes que j'avais notées comme à instruire
étaient précisément celles qui renversaient la conclusion, et elles sont restées ouvertes
cinq semaines.

Pour une plateforme soumise à une contrainte de souveraineté, la conclusion pratique
change du tout au tout. Il y a une voie, elle passe par un partenaire cloud, elle coûte
dix pour cent de plus, et elle demande de vérifier au contrat ce que la documentation ne
promet pas.

## À creuser

Quels modèles sont réellement servis sur l'hôte européen de Google, et dans quelles
régions Bedrock, modèle par modèle. Les pages d'Anthropic renvoient aux documentations des
fournisseurs.

Ce que vaut juridiquement « n'importe quelle région de l'Union européenne » par rapport à
une région nommée. C'est une question de contrat, pas de documentation technique, et elle
se pose à quelqu'un d'autre que moi.
