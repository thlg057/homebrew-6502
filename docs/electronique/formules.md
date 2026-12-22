# Formules fondamentales d'électronique

Cette page rassemble les premières formules utiles pour comprendre et construire notre ordinateur autour du 6502.

L'objectif n'est pas d'apprendre une liste de formules par cœur. Il s'agit de savoir ce qu'elles décrivent, à quoi correspondent les grandeurs et dans quelles situations les utiliser.

Cette page sera complétée au fur et à mesure du projet, lorsque de nouvelles notions deviendront nécessaires.

## 1. Grandeurs et unités

| Grandeur | Symbole | Unité | Symbole de l'unité |
|---|---:|---|---:|
| Tension | U | volt | V |
| Courant | I | ampère | A |
| Résistance | R | ohm | Ω |
| Puissance | P | watt | W |
| Fréquence | f | hertz | Hz |
| Période | T | seconde | s |
| Capacité électrique | C | farad | F |
| Charge électrique | Q | coulomb | C |
| Énergie | E | joule | J |

Les préfixes les plus courants sont :

| Préfixe | Symbole | Facteur |
|---|---:|---:|
| milli | m | 10⁻³ |
| micro | µ | 10⁻⁶ |
| nano | n | 10⁻⁹ |
| pico | p | 10⁻¹² |
| kilo | k | 10³ |
| méga | M | 10⁶ |

Attention à la casse : m signifie milli, tandis que M signifie méga.

## 2. Loi d'Ohm

La loi d'Ohm relie la tension, le courant et la résistance d'un dipôle ohmique :

\[
U = R \times I
\]

On peut également écrire :

\[
I = \frac{U}{R}
\qquad
R = \frac{U}{I}
\]

Avec :

- U : tension aux bornes du composant, en volts (V) ;
- R : résistance, en ohms (Ω) ;
- I : courant, en ampères (A).

**Exemple**

Une résistance de 1 kΩ est branchée sous une tension de 5 V. Le courant théorique vaut :

\[
I = \frac{5}{1000} = 0{,}005\ A = 5\ mA
\]

Cette relation sera notamment utile pour dimensionner la résistance en série avec une LED.

## 3. Puissance électrique

Pour un circuit en courant continu, la puissance électrique s'exprime par :

\[
P = U \times I
\]

En combinant cette relation avec la loi d'Ohm, on obtient aussi :

\[
P = R \times I^2
\qquad
P = \frac{U^2}{R}
\]

Avec :

- P : puissance, en watts (W) ;
- U : tension, en volts (V) ;
- I : courant, en ampères (A) ;
- R : résistance, en ohms (Ω).

**Exemple**

Un circuit alimenté sous 5 V et consommant 100 mA absorbe une puissance de :

\[
P = 5 \times 0{,}1 = 0{,}5\ W
\]

La puissance admissible d'une résistance ou d'un autre composant doit être vérifiée dans sa documentation.

## 4. Fréquence et période

La fréquence indique le nombre de cycles d'un signal périodique par seconde. La période représente la durée d'un cycle complet.

Les deux grandeurs sont inverses :

\[
f = \frac{1}{T}
\qquad
T = \frac{1}{f}
\]

Avec :

- f : fréquence, en hertz (Hz) ;
- T : période, en secondes (s).

| Fréquence | Période |
|---:|---:|
| 1 Hz | 1 s |
| 10 Hz | 100 ms |
| 100 Hz | 10 ms |
| 1 kHz | 1 ms |
| 1 MHz | 1 µs |

Cette relation sera utilisée pour étudier l'horloge du système et mesurer les signaux périodiques.

## 5. Charge électrique d'un condensateur

La charge électrique stockée dans un condensateur idéal est liée à sa capacité et à la tension à ses bornes :

\[
Q = C \times U
\]

Avec :

- Q : charge électrique, en coulombs (C) ;
- C : capacité, en farads (F) ;
- U : tension, en volts (V).

Cette relation décrit l'état du condensateur à une tension donnée. Elle sera utile pour comprendre le rôle des condensateurs dans les circuits de temporisation et de filtrage.

## 6. Énergie stockée dans un condensateur

L'énergie stockée dans un condensateur idéal vaut :

\[
E = \frac{1}{2} C U^2
\]

Avec :

- E : énergie, en joules (J) ;
- C : capacité, en farads (F) ;
- U : tension, en volts (V).

Cette formule permet notamment de comprendre pourquoi un condensateur peut continuer à conserver de l'énergie après la coupure de l'alimentation.

## 7. Constante de temps d'un circuit RC

Dans un circuit constitué d'une résistance R et d'un condensateur C, la constante de temps vaut :

\[
\tau = R \times C
\]

Avec R en ohms et C en farads, la constante de temps τ est exprimée en secondes.

Lors de la charge d'un condensateur à travers une résistance, dans un circuit RC simple, la tension évolue progressivement vers sa valeur finale. Après une constante de temps, elle a atteint environ 63 % de cette valeur lors d'une charge à partir de 0 V.

Lors d'une décharge simple, il reste environ 37 % de la tension initiale après une constante de temps.

Cette notion sera importante pour comprendre les temporisations et le fonctionnement du NE555.

## 8. Formules propres au NE555 en mode astable

Pour le montage astable classique du NE555, avec deux résistances R1 et R2 et un condensateur C, les durées théoriques sont approximativement :

\[
T_H = 0{,}693 \times (R_1 + R_2) \times C
\]

\[
T_L = 0{,}693 \times R_2 \times C
\]

La période complète est :

\[
T = T_H + T_L
\]

La fréquence est donc :

\[
f \approx \frac{1{,}44}{(R_1 + 2R_2)\times C}
\]

Ces expressions correspondent au montage astable classique. Elles constituent des approximations : les caractéristiques réelles dépendent de la variante du 555, des composants et des conditions d'utilisation. Il faudra vérifier le schéma et les caractéristiques dans la documentation du composant effectivement utilisé.

## 9. Méthode d'utilisation

Pour chaque calcul réalisé dans le cadre du projet :

1. Identifier la grandeur recherchée.
2. Relever les valeurs connues et leurs unités.
3. Convertir les unités si nécessaire.
4. Choisir la relation adaptée.
5. Effectuer le calcul.
6. Vérifier que le résultat est cohérent.
7. Comparer, lorsque c'est possible, le résultat théorique à une mesure.

Un calcul théorique ne remplace pas la vérification du montage réel. Les tolérances des composants, les caractéristiques des circuits intégrés et les conditions de mesure peuvent expliquer un écart.

## 10. À compléter au fil du projet

Cette page pourra accueillir de nouvelles relations lorsque nous en aurons besoin, par exemple :

- diviseur de tension ;
- association de résistances en série et en parallèle ;
- charge et décharge d'un condensateur ;
- courant et puissance dissipés dans une résistance ;
- temps de propagation des circuits logiques ;
- caractéristiques temporelles des bus ;
- calculs liés aux résistances de tirage (*pull-up* et *pull-down*).

Les formules seront ajoutées avec leur contexte d'utilisation, leurs limites et un exemple lié à un montage du projet.
