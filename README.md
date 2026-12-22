# Mise à jour de la documentation homebrew-6502

Ce paquet reprend les fichiers fournis et met à jour la documentation à partir des premiers essais physiques du NE555P.

## Modifications

- `docs/construction/premiere-horloge-avec-un-ne555.md` : ajout des mesures et observations réelles, notamment 4,92 V en sortie du module, environ 5 V entre les broches 8 et 1, clignotement variable et lecture de 3,63 V en continu sur OUT au réglage maximal. La limite d'interprétation de cette mesure est explicitée.
- `docs/hardware/status.md` : statut mis à jour en « Testé », avec les limites de caractérisation.
- `docs/hardware/555-clock.md` : distinction entre le premier essai visuel et la validation encore nécessaire pour une utilisation avec le W65C02S.
- `docs/electronique/horloge.md` : mise à jour du texte pédagogique pour refléter l'expérience réalisée.
- `mkdocs.yml` : ajout de la page de construction dans la navigation.

Le schéma existant et les autres documents sont conservés. Le NE555 n'est pas présenté comme une horloge validée pour le W65C02S : aucune connexion au processeur n'est autorisée à ce stade.

## Intégration

Décompresser l'archive, puis copier les fichiers à la racine du dépôt en conservant l'arborescence. Vérifier le diff Git avant de valider les changements.
