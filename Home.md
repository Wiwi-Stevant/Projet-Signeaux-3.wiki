# Home
### Groupe 4
- William STEVANT
- Eliott Sauvenière 
- Rayan Kinet 
- Ismail Mehane

## Table des matières
- [Décomposition du projet](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#us--epic-de-wish-)
- [Technologie et librerie](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#technologie--librerie-possible)
- [idées et reflections](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#technologie--librerie-possible)

## US / EPIC de Wish : 
flemme un peux de faire des epic et us donc on vas juste essayer de décomposer le projet.
- pouvoir importer des photos / prendre des photos
- entré la devise de la monnaie devant nous 
- détecter le montant des pièces
- calculer la somme des pièces détectées
- rechercher le taux de change ?
- afficher le résultat

## Technologie / librairie possible 
- **NumPy** : pratique pour les calculs vus en classe

- **OpenCV** : 
  - simplifie les calculs, on devra moins utiliser des matrices complexes
    - supplément de NumPy
  - permet la transformer de hough (.houghCircles)
  - alternative a hough : .findContours

- **OCR** : traduit les chiffes d'une image en texte 

- Scikit image : 
  - permet la transformer de hough

## Réflexion intéressante : 
utiliser plusieurs détecteurs de valeur d'image et comparer les résultat de chacun d'eux pour s'assurer d'une meilleur fiabilité.
- Risque : ralentir le programme (a tester pour voir si c'est acceptable)
- point fort : meilleur fiabilité. si on utilise un nombre impaire, on prend la valeur la plus ressortit.

2 type de reconnaissance d'image : 
- traitement d'image classique -> OpenCV
  - possibilité
  - définition 

- apprentissage profond ? -> TensorFlow ou PyTorch
  - possibilité
  - définition

c'est quoi la transformé de Hough (en entend beaucoup parler) ?
- permet de détecter des cercle et d'indiquer son centre
  - peux indiquer des chose qui ne sont pas des cercle
  - si des pièces sont super poser, il peux ne pas repérer une pièce (juste à prendre des photos ou il ne sont pas superposer et faire croire à dewulf qu'on a oublier ce cas précis)

c'est quoi Watershed ?
- permet de détecté les pièces mm si elle se touchent ?

pas besoin de détecter le numéro de la pièce car chaque pièce a une taille diffèrent 
- problème : la distance a la quel on prend la photo fait changer la taille de la pièce 
  - solution : refiler le problème à quelqu'un d'autre 

détecteur de bord avec convolution (slide 88)
```
0  1 0
1 -4 1
0  1 0
```

corrélation (slide 98) : pas sure qu'on en ai besoin (si on ne se reffert qu'a la taille de la piece)