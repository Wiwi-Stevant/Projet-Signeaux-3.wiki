# Home
### Groupe 4
- William STEVANT
- Eliott Sauvenière 
- Rayan Kinet 
- Ismail Mehane

## Table des matiere
- [Décomposition du projet](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#us--epic-de-wish-)
- [Technologie et librerie](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#technologie--librerie-possible)
- [idées et reflections](https://github.com/Wiwi-Stevant/Projet-Signeaux-3/wiki#technologie--librerie-possible)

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

- **OpenCV** : 
  - simplifie les calcule, on devra moins utiliser des matrices complexes
    - supplement de NumPy
  - permet la transformer de hough (.houghCircles)
  - alternative a hough : .findContours

- **OCR** : traduit les chiffer d'une image en texte 

- **Modele YOLO** : ?
  - C'est une IA qui va traiter des images et vidéos.

- Scikit image : 
  - permet la transformer de hough

## Reflection interessante : 
utiliser plusieur detecteur de valeur d'image et comparer les resultat de chaqu'un d'eux pour s'assurer d'une meilleur fiabilité.
- Risque : ralentir le programme (a tester pour voir si c'est acceptable)
- point fort : meilleur fiabilité. si on utilise un nombre impaire, on prend la valeur la plus ressortit.

2 type de reconnaisence d'image : 
- traitement d'image classique -> OpenCV
  - possiblité
  - definition 

- apprentissage profond ? -> TensorFlow ou PyTorch
  - possiblité
  - definition

c'est quoi la transformé de hough (en entend beaucoup parler) ?
- permet de detecter des cercle et d'indiquer son centre
  - peux indiquer des chose qui ne sont pas des cercle
  - si des pieces sont super poser, il peux ne pas reperer une pieces (juste a prendre des photos ou il ne sont pas superposer et faire croire a dewulf qu'on a oublier ce cas précis)

c'est quoi watershed ?
- permet de détecté les pieces mm si elle se touchent ?

pas besoin de detecter le numero de la pieces car chaque pieces a une taille different 
- probleme : la distance a la quel on prend la photo fait changer la taille de la piece 
  - solution : refiler le probleme a qqun d'autre 

detecteur de bord avec convolution (slide 88)
```
0  1 0
1 -4 1
0  1 0
```

correlation (slide 98) : pas sure qu'on en ai besoin (si on ne se reffert qu'a la taille de la piece)