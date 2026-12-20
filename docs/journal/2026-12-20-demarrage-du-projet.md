# Démarrage du projet

**Date : 20 décembre 2026**  
**Étape : préparation**

## Pourquoi ce projet ?

L'idée est de construire un ordinateur en partant des composants de base, plutôt que d'assembler une machine déjà conçue.

Le projet s'oriente vers un processeur 6502, plus précisément le W65C02S. L'objectif est autant de comprendre le fonctionnement matériel d'un ordinateur que d'arriver, à terme, à disposer d'une machine autonome avec laquelle interagir.

## Une approche progressive

Nous avons décidé de ne pas commencer par raccorder immédiatement tous les composants au processeur. Il est préférable de comprendre les éléments un par un, de les tester indépendamment, puis de les intégrer.

La première expérience envisagée est la réalisation d'une horloge à base de NE555. Elle permettra de travailler sur les signaux périodiques, la fréquence et la période avant d'étudier les contraintes propres à l'entrée d'horloge du processeur.

## La documentation fera partie du projet

La documentation sera rédigée en français. Les ressources techniques des fabricants et les références en anglais resteront indispensables, mais les explications seront destinées à un lecteur francophone qui souhaite comprendre et reproduire les expériences.

Nous distinguerons les explications théoriques, les montages envisagés et les résultats réellement obtenus.

## Première question : pourquoi une horloge ?

Avant de câbler le premier circuit, une question a été posée : pourquoi un ordinateur a-t-il besoin d'une horloge ?

Cette question a donné lieu à un premier article pédagogique : [Pourquoi un ordinateur a-t-il besoin d'une horloge ?](../electronique/horloge.md).

## Prochaine étape

Identifier le circuit 555 disponible et les composants associés, puis définir un premier montage astable à partir de sa documentation.
