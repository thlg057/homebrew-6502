# Comprendre les signaux numériques

Un circuit numérique représente l'information à l'aide de niveaux électriques interprétés comme des états logiques.

On parle souvent de 0 logique et de 1 logique. Dans un système alimenté en 5 V, ces états sont associés à des plages de tension définies par les caractéristiques électriques des circuits. Il ne faut donc pas supposer que toute tension basse vaut automatiquement 0 et toute tension proche de 5 V vaut automatiquement 1 : les seuils exacts dépendent du composant.

## Un signal qui change d'état

Un signal numérique peut passer d'un niveau bas à un niveau haut, puis revenir au niveau bas. Ces transitions peuvent représenter une information ou rythmer le fonctionnement d'un circuit.

Un signal périodique répète le même motif à intervalles réguliers. C'est le principe utilisé pour une horloge.

## Niveau logique et tension réelle

Les termes « bas » et « haut » décrivent des états logiques, pas nécessairement des tensions exactement égales à 0 V et 5 V.

Pour raccorder deux circuits, il faut vérifier dans leurs datasheets :

- les tensions d'entrée reconnues comme un niveau bas ou haut ;
- les tensions de sortie garanties ;
- le courant que la sortie peut fournir ou absorber ;
- les contraintes temporelles éventuelles.

La compatibilité entre deux composants ne se déduit donc pas uniquement du fait qu'ils sont annoncés comme des circuits « 5 V ».

## Observer un signal

Un multimètre peut mesurer une tension continue ou donner une indication moyenne, mais il ne permet généralement pas de visualiser correctement les transitions rapides d'un signal.

Un oscilloscope permet de représenter la tension en fonction du temps. Il sera particulièrement utile pour observer l'horloge et, plus tard, les signaux du processeur.
