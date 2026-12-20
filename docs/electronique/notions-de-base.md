# Quelques notions d'électronique

Cette page rassemble les notions nécessaires pour aborder progressivement la construction du circuit. Elle sera enrichie au fil des expériences.

## Tension électrique

La tension, exprimée en volts (V), représente une différence de potentiel électrique entre deux points.

Dans un circuit numérique alimenté en 5 V, on rencontre généralement une alimentation positive proche de 5 V et une référence commune appelée masse, souvent notée GND.

La masse sert de référence aux mesures et aux signaux. Les différents circuits d'un même système doivent partager une référence électrique commune, sauf cas particulier d'isolation.

## Courant électrique

Le courant, exprimé en ampères (A), correspond au déplacement de charges électriques. Un composant consomme ou laisse circuler un certain courant selon son fonctionnement et le circuit dans lequel il est placé.

Une alimentation doit pouvoir fournir le courant demandé par l'ensemble du montage. Cela ne signifie pas qu'elle « pousse » en permanence son courant maximal dans le circuit : la charge prélève le courant dont elle a besoin, dans les limites de l'alimentation et du montage.

## Résistance

La résistance, exprimée en ohms (Ω), limite le courant dans un circuit et permet notamment de fixer certaines tensions.

La relation entre tension, courant et résistance est donnée par la loi d'Ohm :

**U = R × I**

où U est la tension, R la résistance et I le courant.

## Condensateur

Un condensateur stocke temporairement de l'énergie électrique. Sa capacité s'exprime en farads (F), généralement en microfarads (µF), nanofarads (nF) ou picofarads (pF) dans les petits montages.

Les condensateurs peuvent servir au filtrage de l'alimentation, au découplage près des circuits intégrés ou à déterminer la temporisation d'un circuit comme le NE555.

## Attention à l'alimentation

Le projet s'oriente vers une électronique logique alimentée en 5 V. Une pile de 9 V ne doit jamais être raccordée directement à une entrée ou à une broche d'alimentation prévue pour 5 V.

Avant toute mise sous tension, il faudra identifier la source, vérifier sa tension au multimètre et contrôler la polarité.
