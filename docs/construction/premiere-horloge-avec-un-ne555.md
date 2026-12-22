# Première horloge avec un NE555

## Objectif

Cette première expérience consiste à utiliser un NE555P en mode astable. Dans ce mode, le circuit produit en continu un signal périodique : sa sortie passe alternativement à un niveau bas et à un niveau haut.

Une LED reliée à la sortie permet de rendre cette oscillation visible. Un potentiomètre permet de faire varier la durée du cycle et donc la fréquence du clignotement.

Cette expérience sert à découvrir le fonctionnement d'un circuit intégré, le repérage de ses broches, le rôle d'un réseau RC et la mesure d'un signal. Elle ne constitue pas encore l'horloge du W65C02S : la compatibilité électrique et temporelle devra être vérifiée séparément avant toute connexion au processeur.

## Composants utilisés

| Repère | Composant | Valeur |
|---|---|---:|
| U1 | NE555P | — |
| R1 | Résistance | 10 kΩ |
| R2 | Résistance fixe | 1 kΩ |
| P1 | Potentiomètre linéaire | 100 kΩ |
| C1 | Condensateur électrolytique | 10 µF |
| RLED | Résistance en série avec la LED | 1 kΩ |
| D1 | LED | — |
| — | Alimentation régulée | 5 V |

Un condensateur de 10 nF entre la broche 5 et la masse peut être ajouté pour filtrer l'entrée de contrôle. Il est facultatif pour ce premier montage. Un condensateur céramique de découplage de 100 nF entre les broches 8 et 1, placé près du NE555, est recommandé.

## Schéma

![Schéma du NE555 astable avec potentiomètre et LED](../electronique/images/ne555-astable-potentiometre-led.png)

**Important :** l'illustration donne une vue d'ensemble du câblage. Pour le potentiomètre, relier le curseur (broche centrale) à l'une des deux broches extérieures afin de l'utiliser comme résistance variable. La résistance variable est placée en série avec R2, entre la broche 7 et le nœud commun des broches 2 et 6.

La formule de fréquence à utiliser est celle donnée plus bas dans cette page. La formule imprimée dans le panneau de l'illustration est simplifiée de manière incorrecte : elle omet le facteur 2 appliqué à la branche R2 + potentiomètre.

## Repérage des broches

Placer le NE555P avec son encoche vers le haut et regarder le composant de dessus. La numérotation progresse dans le sens inverse des aiguilles d'une montre :

| Côté gauche, de haut en bas | Côté droit, de haut en bas |
|---|---|
| 1 — GND | 8 — VCC |
| 2 — TRIG | 7 — DISCH |
| 3 — OUT | 6 — THRESH |
| 4 — RESET | 5 — CONTROL |

Une confusion de numérotation a été rencontrée pendant le premier câblage : les broches 5 à 8 avaient été repérées dans le mauvais ordre. Toujours identifier l'encoche avant de compter les broches.

## Câblage

| Broche | Connexion |
|---|---|
| 1 — GND | Masse (0 V) |
| 2 — TRIG | Reliée à la broche 6 et au nœud de temporisation |
| 3 — OUT | Vers RLED puis la LED, en série, jusqu'à la masse |
| 4 — RESET | +5 V |
| 5 — CONTROL | Non connectée pour le premier essai, ou 10 nF vers la masse |
| 6 — THRESH | Reliée à la broche 2 et au nœud de temporisation |
| 7 — DISCH | Jonction entre R1 et la branche R2 + potentiomètre |
| 8 — VCC | +5 V |

Le réseau de temporisation se câble ainsi :

1. Relier R1 (10 kΩ) entre +5 V et la broche 7.
2. Relier R2 (1 kΩ) entre la broche 7 et une borne extérieure du potentiomètre.
3. Relier le curseur central du potentiomètre à son autre borne extérieure. Ce point commun constitue l'extrémité variable côté temporisation.
4. Relier ce point commun aux broches 2 et 6.
5. Relier le condensateur C1 (10 µF) entre ce nœud et la masse, avec sa borne positive côté broches 2 et 6 et sa borne négative à la masse.

La LED est branchée sur la broche 3 : sortie 3, résistance RLED de 1 kΩ, anode de la LED, cathode vers la masse. Si la LED ne s'allume pas, vérifier son sens et le câblage avant de conclure à une panne du NE555.

## Rôle des composants

Chaque composant a une fonction précise. Le NE555 ne fait pas clignoter la LED tout seul : il s'appuie sur les résistances et le condensateur pour fabriquer un signal qui change régulièrement d'état.

### Le NE555P : le circuit qui pilote le montage

Le NE555 est le circuit intégré qui commande l'ensemble. Dans ce montage, il est utilisé en mode **astable** : il ne reste pas dans un état stable, mais répète continuellement un cycle. Sa sortie (broche 3) passe alternativement à un niveau bas puis à un niveau haut.

À l'intérieur, deux comparateurs surveillent la tension du condensateur. Une bascule mémorise l'état à appliquer à la sortie, et un transistor interne permet de décharger le condensateur par la broche 7.

### R1, R2 et le potentiomètre : ils règlent la vitesse

- **R1 (10 kΩ)** relie le +5 V à la broche 7. Elle participe au chemin de charge du condensateur et fixe une partie de la durée du cycle.
- **R2 (1 kΩ)** est une résistance fixe placée en série avec le potentiomètre. Elle évite que la résistance de cette branche puisse tomber à zéro et participe à la charge et à la décharge du condensateur.
- **P1 (100 kΩ)** est une résistance réglable. En tournant son axe, on modifie la résistance de la branche R2 + P1. Cela change le temps nécessaire au condensateur pour atteindre les seuils du NE555, et donc la fréquence du clignotement.

Le potentiomètre est câblé en résistance variable : son curseur central est relié à l'une de ses bornes extérieures. R2 et P1 sont en série entre la broche 7 et le nœud commun des broches 2 et 6.

### C1 : le composant qui crée la temporisation

**C1 (10 µF)** est le condensateur de temporisation. Il se charge puis se décharge au fil du cycle. Le NE555 surveille sa tension :

- lorsqu'elle monte vers environ 2/3 de la tension d'alimentation, le NE555 déclenche la décharge ;
- lorsqu'elle redescend vers environ 1/3 de la tension d'alimentation, le NE555 relance la charge.

Cette alternance fait recommencer le cycle. Avec une capacité plus grande, les variations de tension sont généralement plus lentes ; avec une capacité plus faible, elles sont plus rapides, toutes choses égales par ailleurs.

C1 est électrolytique et polarisé : sa borne positive est reliée au nœud des broches 2 et 6, sa borne négative à la masse. Il faut respecter ce sens.

### RLED et D1 : rendre le signal visible

- **D1 (LED)** transforme le signal électrique en lumière. Elle permet de voir les changements d'état de la sortie.
- **RLED (1 kΩ)** limite le courant qui traverse la LED. Sans cette résistance, un courant trop important pourrait endommager la LED ou la sortie du NE555.

La résistance et la LED sont montées en série entre la broche 3 (OUT) et la masse. La LED ne sert donc pas à créer l'oscillation : elle sert uniquement à la rendre visible.

### L'alimentation : fournir une tension stable

L'alimentation fournit environ **5 V** au montage. La broche 8 (VCC) reçoit le +5 V et la broche 1 (GND) est reliée à la masse, qui constitue la référence de tension du circuit. La broche 4 (RESET) est reliée au +5 V pour empêcher la remise à zéro du NE555 pendant le fonctionnement normal.

### Condensateurs facultatifs ou de protection contre les perturbations

Deux petits condensateurs peuvent être présents autour du NE555, mais ils n'ont pas le même rôle :

- **10 nF entre la broche 5 (CONTROL) et la masse** : il peut aider à filtrer les petites perturbations sur l'entrée de contrôle. Il est facultatif dans ce premier montage.
- **100 nF entre les broches 8 (VCC) et 1 (GND)** : c'est un condensateur de découplage. Placé près du circuit intégré, il aide à absorber les petites variations rapides de l'alimentation. Il est recommandé, même s'il ne crée pas la temporisation.

Ces condensateurs ne remplacent pas C1 : C1 détermine la temporisation, tandis que les petits condensateurs servent au filtrage et à la stabilité électrique.

### Résumé du rôle de chaque composant

| Composant | Rôle simple |
|---|---|
| NE555P | Produit le signal qui alterne entre deux états |
| R1, 10 kΩ | Participe au chemin de charge et règle la temporisation |
| R2, 1 kΩ | Fixe une résistance minimale dans la branche réglable |
| P1, 100 kΩ | Permet de faire varier la vitesse du clignotement |
| C1, 10 µF | Se charge et se décharge pour créer la temporisation |
| RLED, 1 kΩ | Limite le courant dans la LED |
| D1, LED | Rend les impulsions visibles |
| Alimentation 5 V | Fournit l'énergie au montage |
| Condensateur 10 nF (facultatif) | Filtre l'entrée de contrôle du NE555 |
| Condensateur 100 nF (recommandé) | Découple l'alimentation du circuit intégré |

## Fonctionnement

Le condensateur C1 se charge à travers R1 et la branche constituée de R2 et du potentiomètre. Lorsque sa tension atteint environ les deux tiers de la tension d'alimentation, le NE555 bascule et son transistor interne relié à la broche 7 permet la décharge du condensateur à travers R2 et le potentiomètre. Lorsque la tension descend vers un tiers de l'alimentation, le circuit bascule à nouveau et le cycle recommence.

Les broches 2 et 6 sont donc reliées ensemble au condensateur. La broche 7 est le point de décharge, situé entre R1 et la branche R2 + potentiomètre.

## Formules et estimation de la fréquence

On note :

- R1 = 10 kΩ ;
- R2' = R2 + P, où P est la résistance effective réglée par le potentiomètre ;
- C = 10 µF.

Les durées approximatives sont :

\[
T_H \approx 0{,}693 (R_1 + R_2') C
\]

\[
T_L \approx 0{,}693 R_2' C
\]

La période et la fréquence sont :

\[
T = T_H + T_L
\qquad
f \approx \frac{1{,}44}{(R_1 + 2R_2')C}
\]

Avec R2 fixe de 1 kΩ et un potentiomètre de 100 kΩ, la fréquence théorique est approximativement comprise entre 0,68 Hz et 12 Hz, selon le réglage. Les valeurs réelles dépendent des tolérances des composants et des caractéristiques du NE555P.

## Vérifications avant la mise sous tension

- Vérifier l'orientation du NE555 et le repérage de l'encoche.
- Vérifier que la broche 8 est reliée au +5 V et la broche 1 à la masse.
- Vérifier que la broche 4 est reliée au +5 V.
- Vérifier que les broches 2 et 6 sont reliées ensemble.
- Vérifier le sens du condensateur électrolytique : positif vers les broches 2 et 6, négatif vers la masse.
- Vérifier le câblage du potentiomètre, curseur relié à une borne extérieure.
- Vérifier le sens de la LED et la présence de sa résistance en série.
- Vérifier que l'alimentation est bien régulée à 5 V.

## Validation de l'expérience

Le montage ne sera considéré comme validé qu'après observation d'un clignotement régulier et vérification de l'effet du potentiomètre. Une mesure de tension continue au multimètre sur la broche 3 ne suffit pas, à elle seule, à prouver que le signal oscille : le multimètre peut afficher une valeur moyenne.

Les premiers essais sur breadboard ont été réalisés avec un NE555P. Le montage produit bien un clignotement visible et le potentiomètre permet d'en modifier la vitesse.

| Vérification | Résultat observé | Statut |
|---|---|---|
| Tension mesurée à la sortie du module d'alimentation | 4,92 V | Mesuré |
| Tension entre les broches 8 (VCC) et 1 (GND) du NE555 | Environ 5 V | Mesuré |
| Clignotement de la LED | Clignotement visible | Observé |
| Variation avec le potentiomètre | La vitesse du clignotement varie | Observé |
| Potentiomètre en butée, fréquence élevée | La LED semble rester allumée en continu | Observé |
| Tension continue mesurée sur la broche 3 (OUT), potentiomètre au maximum | 3,63 V | Mesuré, interprétation limitée |
| Fréquence, période et rapport cyclique | Non mesurés | À mesurer avec un oscilloscope ou un fréquencemètre |

La valeur de 3,63 V est une lecture en mode tension continue du multimètre. Elle peut correspondre à une moyenne du signal si la sortie commute rapidement, mais cette seule mesure ne permet pas de confirmer la forme du signal, sa fréquence, ni ses niveaux haut et bas. Le clignotement observé et sa variation avec le potentiomètre constituent les indices pratiques du fonctionnement du montage.

À fréquence élevée, l'œil ne distingue plus les alternances et la LED peut sembler allumée en permanence. Cela ne signifie pas nécessairement que la sortie est bloquée à l'état haut.

**Bilan provisoire :** le montage est assemblé et son comportement d'oscillateur est observé visuellement. La fréquence et les caractéristiques électriques de la sortie restent à mesurer. Le montage est donc considéré comme testé, mais pas encore caractérisé complètement.

## Limite par rapport à l'ordinateur 6502

Ce montage est une expérience pédagogique. Il ne faut pas connecter directement sa sortie au W65C02S sans avoir vérifié les caractéristiques électriques, les niveaux logiques, les exigences d'horloge et les temps de montée et de descente dans les documentations des composants. Une solution d'horloge adaptée au processeur sera définie dans une étape ultérieure.
