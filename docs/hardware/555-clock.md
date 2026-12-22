# Horloge astable au 555 — étude préliminaire

**Statut : premier montage assemblé et testé visuellement**  
Un NE555P a été monté sur breadboard avec une LED et un potentiomètre. Le clignotement est visible et sa vitesse varie avec le potentiomètre. Les mesures de fréquence, de période et des niveaux de sortie restent à faire. Cette page conserve l'étude des exigences pour une éventuelle utilisation comme horloge du W65C02S ; elle ne vaut pas validation d'une connexion au processeur. Voir le [compte rendu de l'expérience](../construction/premiere-horloge-avec-un-ne555.md).

## Objectif

Construire séparément, sur breadboard et sous 5 V, un oscillateur astable réglable autour de 1 Hz, puis à des fréquences plus élevées. Le W65C02S ne sera pas raccordé à cette étape.

## Fonctionnement

Le 555 comporte deux comparateurs, un verrou logique et un transistor de décharge. En mode astable, le condensateur de temporisation oscille entre environ un tiers et deux tiers de VCC. Quand sa tension passe sous le seuil bas, la sortie passe à l'état haut et le condensateur se charge à travers RA et RB. Au seuil haut, la sortie passe à l'état bas ; le transistor interne de la broche 7 conduit et le condensateur se décharge à travers RB. Le cycle recommence.

| Broche | Nom | Rôle en astable |
| ---: | --- | --- |
| 1 | GND | Masse commune |
| 2 | TRIG | Reliée à THRES et au condensateur ; détecte le seuil bas |
| 3 | OUT | Sortie carrée à observer |
| 4 | RESET | Actif bas ; maintenu à VCC pour autoriser l'oscillation |
| 5 | CONT | Contrôle des seuils internes ; découplage proposé vers GND |
| 6 | THRES | Reliée à TRIG et au condensateur ; détecte le seuil haut |
| 7 | DISCH | Décharge le condensateur par le transistor interne |
| 8 | VCC | Alimentation positive |

## Réseau de temporisation et formules

Topologie candidate, à confirmer après lecture du marquage :

```text
+5 V -- RA --+-- RB --+---- broches 2 (TRIG) et 6 (THRES)
             |        |
          broche 7    C
                      |
                     GND
```

La broche 8 et la broche 4 vont à +5 V ; la broche 1 va à GND. La broche 5 reçoit le condensateur de découplage proposé de 10 nF vers GND. Le condensateur de temporisation C est polarisé vers GND si c'est un électrolytique : son pôle positif rejoint le nœud des broches 2 et 6.

```text
tH ≈ 0,693 × (RA + RB) × C
tL ≈ 0,693 × RB × C
T  ≈ 0,693 × (RA + 2 × RB) × C
f  ≈ 1,44 / ((RA + 2 × RB) × C)
Rapport cyclique haut ≈ (RA + RB) / (RA + 2 × RB)
```

Le montage astable classique produit un rapport cyclique haut supérieur à 50 % : la charge passe par RA et RB, tandis que la décharge passe par RB seul.

## Valeurs candidates, non figées

| Variante | RA | RB | C | Fréquence calculée | Rapport haut calculé |
| --- | ---: | ---: | ---: | ---: | ---: |
| Départ fixe près de 1 Hz | 47 kΩ | 47 kΩ | 10 µF | 1,02 Hz | 66,7 % |
| Réglable autour de 1 Hz | 10 kΩ | 10 kΩ + potentiomètre 100 kΩ | 10 µF | environ 0,63 à 4,8 Hz | varie avec le réglage |

Pour la variante réglable, remplacer C par 1 µF ou 100 nF permettrait d'explorer deux plages supérieures (environ ×10 à chaque changement). Un potentiomètre linéaire câblé en résistance variable avec son curseur relié à une extrémité évite une interruption du chemin de temporisation si le curseur perd le contact.

Un condensateur électrolytique de 10 µF peut avoir une tolérance importante : la fréquence mesurée ne sera donc pas exactement la valeur calculée. Les valeurs devront être arrêtées après identification du composant et accord sur la variante choisie.

## Alimentation et observation

Composants candidats :

- Alimentation régulée 5 V avec limitation de courant si disponible.
- Breadboard et fils.
- Condensateur céramique 100 nF entre VCC (broche 8) et GND (broche 1), placé près du circuit.
- Condensateur céramique 10 nF entre CONT (broche 5) et GND, selon le circuit d'application TI.
- Condensateur de temporisation 10 µF, puis éventuellement 1 µF et 100 nF pour les autres plages.
- Résistances de temporisation, potentiomètre si la variante réglable est retenue.
- Multimètre pour l'alimentation ; oscilloscope ou fréquencemètre pour fréquence, niveaux et rapport cyclique.

Une LED indicatrice peut être raccordée à OUT (broche 3) en série avec une résistance, par exemple 2,2 kΩ vers GND. Elle visualiserait la phase haute. Le courant dépendra de la LED et de la tension de sortie réelle ; la LED n'est pas un instrument de mesure. À des fréquences plus élevées, elle semblera allumée en continu.

## Signaux et caractéristiques de sortie

La sortie d'un NE555 bipolaire est une sortie active, capable de fournir ou d'absorber du courant, mais son niveau haut n'est pas nécessairement égal à VCC. La fiche TI donne par exemple, à VCC = 5 V et avec un courant de sortie haut de 100 mA, un niveau haut minimal de 2,75 V. Cette condition de forte charge ne représente pas l'usage léger d'une entrée logique, mais elle montre qu'il faut examiner la charge et les garanties électriques plutôt que supposer une sortie rail-à-rail.

La sortie de l'oscillateur sera mesurée avec une charge légère. Ne pas la raccorder au W65C02S pendant cette étape.

## Préparation de la future connexion au W65C02S

À 5 V, la datasheet WDC exige pour PHI2 un niveau haut de VDD − 0,4 V ; au bord bas de la plage d'alimentation (4,75 V), cela représente 4,35 V. Elle spécifie aussi des durées minimales de 35 ns pour les phases hautes et basses et un temps de montée/descente maximal de 5 ns. À 1 Hz, les durées des phases seront largement suffisantes, mais cela ne règle pas les exigences de niveau haut et de transition.

Pour la famille xx555, TI donne des temps de montée et de descente typiques de 100 ns et des maxima de 300 ns dans les conditions d'essai de la fiche. Ces valeurs dépassent les 5 ns spécifiés par WDC. Par ailleurs, les garanties de niveau haut doivent être confrontées à l'exigence propre de PHI2. **La connexion directe n'est donc pas approuvée à ce stade** ; une adaptation logique pourra être étudiée après identification du 555 et mesure du signal. Aucun fil vers le processeur n'est prévu dans ce montage.

## Procédure de mesure à préparer

1. Vérifier hors tension le câblage et la polarité du condensateur électrolytique.
2. Régler et mesurer l'alimentation à environ 5 V avant de l'appliquer au montage.
3. Mesurer la tension d'alimentation aux broches 8 et 1.
4. Observer OUT à l'oscilloscope ; relever ses niveaux bas et haut.
5. Mesurer la période, calculer `f = 1/T`, puis mesurer les durées haute et basse.
6. Calculer le rapport cyclique haut `tH/T` et comparer les mesures aux calculs.
7. Faire varier RB ou C, relever les valeurs et noter les écarts.

| Essai | VCC mesuré (V) | VOUT bas (V) | VOUT haut (V) | tH | tL | Fréquence mesurée | Rapport haut | Composants / réglage | Observations |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| À compléter après assemblage | — | — | — | — | — | — | — | — | — |

## Schémas et statut

Le premier montage physique est décrit dans le [compte rendu de la première horloge](../construction/premiere-horloge-avec-un-ne555.md). Les observations confirment un clignotement dont la vitesse varie avec le potentiomètre. La caractérisation électrique reste incomplète : fréquence, période, niveaux haut et bas et rapport cyclique devront être mesurés avec un instrument adapté. La connexion au W65C02S reste interdite tant que les exigences électriques et temporelles ne sont pas démontrées.

## Références

- [TI — datasheet xx555 (NA555, NE555, SA555, SE555)](https://www.ti.com/lit/ds/symlink/ne555.pdf) : broches, astable, équations, découplage et caractéristiques électriques.
- [WDC — datasheet W65C02S](https://www.wdc65xx.com/wdc/documentation/w65c02s.pdf) : exigences électriques et temporelles de PHI2.
