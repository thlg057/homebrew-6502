# Pourquoi construire un ordinateur autour du 6502 ?

Le 6502 est un processeur 8 bits qui a marqué l'histoire de la micro-informatique. Il a notamment été utilisé dans plusieurs ordinateurs et consoles emblématiques.

Mais l'intérêt de ce projet n'est pas uniquement historique. Le 6502 constitue un point de départ intéressant pour explorer concrètement l'architecture d'un ordinateur : le processeur, la mémoire, les bus et les circuits d'entrée-sortie.

## Un ordinateur que l'on peut comprendre

Dans un ordinateur moderne, une grande partie de l'électronique est intégrée dans des circuits complexes. Il est difficile d'observer directement les échanges entre les différents éléments.

Avec un système construit progressivement autour d'un 6502, les principaux signaux peuvent être étudiés séparément. On peut notamment observer le bus d'adresses, le bus de données et les signaux de contrôle.

Cette approche permet de relier les notions apprises en programmation et en architecture logicielle à leur réalisation électronique.

## Le choix du W65C02S

Le projet s'oriente vers le W65C02S, une version CMOS du processeur 6502 proposée par Western Design Center.

Le choix définitif du circuit et de ses conditions d'utilisation devra toujours être vérifié à partir de la documentation officielle du fabricant, en particulier pour le brochage, les niveaux électriques et les caractéristiques temporelles.

## Une construction progressive

Le processeur ne sera pas connecté à tous ses périphériques dès le départ. Nous commencerons par comprendre et tester les fonctions élémentaires, avant de construire le système autour de lui.

La première étape envisagée est l'étude d'une horloge simple à base de NE555. Elle permettra de comprendre la génération d'un signal périodique avant d'aborder l'horloge du processeur.

## Références

- [Western Design Center](https://www.westerndesigncenter.com/) : documentation du fabricant à consulter pour le W65C02S.
