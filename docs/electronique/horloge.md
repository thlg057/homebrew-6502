# Pourquoi un ordinateur a-t-il besoin d'une horloge ?

Avant de commencer à construire notre ordinateur autour du 6502, une question simple s'est posée :

> Pourquoi un ordinateur a-t-il besoin d'une horloge ?

La réponse courte est qu'une horloge fournit un rythme commun qui permet de synchroniser les opérations du processeur et, selon l'architecture, celles d'autres circuits.

## Une analogie : le chef d'orchestre

Imaginons un orchestre. Chaque musicien joue sa partie, mais il faut un rythme commun pour que l'ensemble reste coordonné.

L'horloge joue un rôle comparable dans un ordinateur. Elle fournit un signal périodique qui sert de référence temporelle. Le processeur s'appuie sur ce signal pour organiser les différentes étapes de son fonctionnement.

Sans cette référence, les circuits synchrones ne sauraient pas à quels instants effectuer certaines opérations.

## Un signal périodique

Une horloge numérique est généralement représentée par un signal qui alterne entre un niveau bas et un niveau haut.

Deux notions permettent de le caractériser :

- **La période** est la durée d'un cycle complet.
- **La fréquence** est le nombre de cycles effectués en une seconde.

La fréquence est exprimée en hertz (Hz). La période et la fréquence sont liées par la relation :

**T = 1 / f**

Quelques exemples :

| Fréquence | Durée d'une période |
|---:|---:|
| 1 Hz | 1 seconde |
| 10 Hz | 100 millisecondes |
| 100 Hz | 10 millisecondes |
| 1 kHz | 1 milliseconde |
| 1 MHz | 1 microseconde |

Une fréquence plus élevée signifie que les cycles se répètent plus rapidement.

## Quel est le rôle de l'horloge dans le processeur ?

Le processeur utilise les cycles d'horloge pour coordonner ses opérations : accéder à la mémoire, lire une instruction, effectuer des calculs ou communiquer avec un périphérique.

Il ne faut toutefois pas confondre cycle d'horloge et instruction. Une instruction nécessite généralement plusieurs cycles, selon l'instruction et les conditions d'exécution.

L'horloge ne signifie pas non plus que tous les composants de l'ordinateur possèdent nécessairement leur propre horloge. Certains circuits, comme de nombreuses mémoires asynchrones, répondent aux signaux de commande du processeur sans être pilotés par une horloge dédiée.

## Pourquoi commencer lentement ?

Une horloge lente est plus facile à observer et à comprendre. Elle permet de suivre les changements d'état sans commencer immédiatement avec des fréquences élevées.

Nous avons commencé par étudier la génération d'un signal avec un NE555. Le montage réalisé permet d'observer le clignotement d'une LED et de constater l'effet d'un potentiomètre sur la vitesse. La fréquence et la période restent à mesurer avec un instrument adapté.

**Important :** le signal produit par le NE555 ne sera pas raccordé au W65C02S avant vérification de la documentation du processeur. Il faudra notamment contrôler les niveaux électriques et les exigences temporelles de son entrée d'horloge.

## Une première expérience

Un premier oscillateur astable à base de NE555P a été assemblé sur breadboard. La LED clignote et le potentiomètre fait varier la vitesse du clignotement. Le détail du câblage et les résultats des premiers essais sont consignés dans [Première horloge avec un NE555](../construction/premiere-horloge-avec-un-ne555.md).

## Question complémentaire

**Est-ce que chaque impulsion d'horloge correspond à une instruction exécutée ?**

Non. Une instruction du processeur peut nécessiter plusieurs cycles d'horloge. L'horloge fournit le rythme de référence, tandis que le processeur détermine les opérations à réaliser au fil de ces cycles.
