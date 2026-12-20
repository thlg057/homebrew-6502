# Vue d'ensemble de l'architecture

## Intention

Le projet vise à construire progressivement un ordinateur autonome autour d'un processeur W65C02S.

L'architecture détaillée n'est pas encore figée. Cette page présente les grands blocs envisagés, sans prétendre décrire un circuit déjà réalisé.

## Blocs fonctionnels envisagés

- **Processeur :** W65C02S, sous réserve de confirmer les conditions d'utilisation à partir de la documentation du fabricant.
- **Horloge :** génération et distribution du signal nécessaire au fonctionnement du processeur.
- **Reset :** circuit assurant un démarrage dans un état connu.
- **Mémoire :** mémoire vive pour les données et l'exécution, mémoire non volatile pour le programme de démarrage.
- **Entrées-sorties :** circuits permettant au processeur de communiquer avec des périphériques.
- **Interface utilisateur :** clavier et affichage, dont les solutions techniques restent à étudier.

## Progression envisagée

La construction sera découpée en étapes : étude de l'horloge, alimentation et reset, processeur et bus, mémoire, entrées-sorties, puis interfaces utilisateur.

L'ordre exact et les composants retenus seront précisés au fur et à mesure des études et des essais.

## Règle de validation

Un bloc fonctionnel ne sera considéré comme validé qu'après réalisation d'un test documenté. Les schémas prévisionnels, simulations et hypothèses seront identifiés comme tels.
