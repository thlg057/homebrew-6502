# Construire une première horloge avec un NE555

## Objectif

Avant de raccorder une horloge au processeur 6502, nous allons réaliser un oscillateur indépendant à base de NE555.

Cette expérience doit permettre de comprendre comment un circuit électronique peut produire un signal périodique, et de relier les valeurs des composants à la fréquence obtenue.

**État : préparation. Le montage n'est pas encore documenté comme réalisé ou testé.**

## Matériel

La liste définitive sera établie après identification des composants disponibles. Le montage nécessitera notamment :

- un circuit temporisateur de type 555 ;
- une breadboard et des fils de connexion ;
- une alimentation adaptée à la variante exacte du 555 ;
- des résistances et un condensateur adaptés à la fréquence recherchée ;
- un multimètre, puis idéalement un oscilloscope pour observer le signal.

Il existe plusieurs variantes du 555, notamment des versions bipolaires et CMOS. Le marquage exact du composant devra être relevé avant de choisir le schéma et les valeurs.

## Principe

En configuration astable, le 555 peut produire un signal qui alterne continuellement entre un niveau bas et un niveau haut.

La fréquence dépend principalement des résistances et du condensateur du circuit de temporisation.

Pour la configuration astable classique, une formule d'approximation couramment utilisée est :

**f ≈ 1,44 / ((R1 + 2 × R2) × C)**

Cette formule donne une première estimation. Les valeurs réelles et la forme du signal dépendront du circuit et des caractéristiques du composant.

## Avant de câbler

Nous vérifierons d'abord :

1. le marquage exact du circuit 555 ;
2. sa datasheet et son brochage ;
3. la tension d'alimentation autorisée ;
4. les valeurs des résistances et condensateurs disponibles ;
5. la tension réelle de l'alimentation au multimètre.

Le brochage classique d'un NE555 en boîtier DIP-8 est souvent présenté ainsi : 1 GND, 2 TRIG, 3 OUT, 4 RESET, 5 CONTROL, 6 THRESH, 7 DISCH et 8 VCC. Il faudra néanmoins confirmer le brochage de la référence effectivement utilisée.

## Essais prévus

Une fois le montage défini et assemblé, nous chercherons à :

- vérifier que le circuit oscille ;
- mesurer ou observer la période ;
- calculer la fréquence correspondante ;
- comparer la mesure à la valeur théorique ;
- faire varier la fréquence en modifiant les composants, si le montage le permet.

Les valeurs choisies, les mesures et les éventuelles corrections seront ajoutées ici après les essais.

## Lien avec le processeur 6502

Cette expérience est indépendante du processeur. Le signal de sortie du NE555 ne sera raccordé à l'entrée d'horloge du W65C02S qu'après vérification de la compatibilité électrique et temporelle à partir des documentations des deux composants.

## Résultats

À compléter après réalisation du montage.
