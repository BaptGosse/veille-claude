# Synthèse - Modèles

Dernière mise à jour : 16 décembre 2026. Appuyée sur douze fiches de premier cercle.

## Ce qu'on sait aujourd'hui

**Le choix d'un modèle ne se joue pas sur les capacités affichées.** Les quatre modèles
courants ont la même fenêtre de contexte et la même sortie maximale. Ce qui les sépare est
le prix, avec un facteur 80 entre les deux extrêmes, et la latence.

**Le prix baisse d'environ vingt pour cent à chaque montée de version**, mais par vagues.
Quatre sorties entre le 22 septembre et le 9 novembre, puis plus rien pendant cinq
semaines.

**Attention au chiffre communiqué.** Les annonces parlent de coût par tâche, qui baisse
plus vite que le prix par token. Seul le prix au token est contractuel.

**Attention aussi aux seuils.** Haiku 5.5 passe de 0,10 à 0,50 dollar en entrée au-delà de
cent mille tokens d'invite. Le modèle le moins cher ne l'est que pour des invites courtes.

**Un score publié n'est pas utilisable tel quel.** Les résultats sont relevés à l'effort
maximum, et le même modèle affiche des chiffres différents selon l'annonce qui le cite.

**Le choix du modèle est aussi un choix de régime de rétention.** Fable et Mythos imposent
trente jours de conservation et sortent du zero data retention.

**La voie de déploiement se décide avant le modèle.** Six voies existent, et selon celle
qu'on prend, le responsable de traitement est Anthropic ou le fournisseur de cloud.

## Ce qui a changé depuis le début de la veille

Du 22 septembre au 9 novembre, quatre modèles. Du 12 novembre au 16 décembre, aucun, et
aucun changement de prix. En revanche l'outillage d'exploitation s'est étoffé sans
discontinuer : agents gérés auto-hébergés, API de conformité, analyse, outils asynchrones,
export OpenTelemetry sorti de version d'essai.

Deux échéances sont tombées. Sonnet 4.5 a été retiré le 30 novembre, comme annoncé six
semaines plus tôt. Opus 4.5 a été déprécié le 23 novembre, pour un retrait le 22 janvier
2027. Et le mode rapide d'Opus 4.8 a disparu le 30 novembre sans que le modèle bouge.

## Ce qui reste ouvert

**La zone d'exécution a changé de réponse.** En novembre j'avais conclu qu'aucune voie ne
permettait une inférence européenne. C'était faux, parce que je n'avais lu que la
documentation d'Anthropic. Les deux partenaires cloud proposent une zone européenne, à dix
pour cent de plus. Avec trois réserves : pas de région nommée pour la gamme actuelle, un
routage décrit mais pas d'engagement écrit, et la liste des modèles concernés introuvable.

**Les system cards** n'ont toujours pas été lues. C'est là qu'est le protocole complet des
évaluations.

**Les outils asynchrones** lancés le 9 décembre ne sont pas disponibles sur tous les
modèles. À vérifier, parce que ça touche directement le choix du modèle.
