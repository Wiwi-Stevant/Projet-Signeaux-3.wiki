# Home
## Table des matiere
- [Décomposition du projet](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#us--epic-de-wish-)
- [Technologie et librerie](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#technologie--librerie-possible)
- [idées et reflections](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#technologie--librerie-possible)

## Objectifs : 
**Objectif** : concevoir un système qui calcule la somme totale d'un ensemble de pièces de monnaie (d'une devise quelconque autre que l'€) réparties sur une table.

**MVP** : traitement d’une image avec les pièces de monnaie ; détection automatique du montant total déposé sur la table avec affichage du résultat à l’utilisateur.

## US / EPIC de Wish : 
flemme un peux de faire des epic et us donc on vas juste essayer de décomposer le projet.
- pouvoir importer des photos / prendre des photos
- entré la devise de la monaie devant nous 
- detecter le montant des pieces
- calculé la somme des pieces detecté
- rechercher le taux de change ?
- afficher le resultat

## Technologie / librerie possible 
- **NumPy** : pratique pour les calcule et vue en classe
- **OpenCV** : simplifie les calcule, on devra moins utiliser des matrices complexes
  - supplement de NumPy
- **OCR** : traduit les chiffer d'une image en texte 

## Reflection interessante : 
utiliser plusieur detecteur de valeur d'image et comparer les resultat de chaqu'un d'eux pour s'assurer d'une meilleur fiabilité.
- Risque : ralentir le programme (a tester pour voir si c'est acceptable)
- point fort : meilleur fiabilité. si on utilise un nombre impaire, on prend la valeur la plus ressortit.
