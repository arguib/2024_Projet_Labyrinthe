# IENAC_Projet_Labyrinthe

Un projet de programmation Python pour les ingénieurs ENAC 1ère année (équivalent L3), réalisé entre novembre 2023 et février 2024. Le sujet est basé sur la *micromouse competition*, un évènement académique annuel en robotique, organisé sous forme de compétition. Dans ce sujet, on ne traite que la partie programmation (algorithmes de parcours du labyrinthe), en simplifiant certaines règles.

## Explication du sujet
L'objectif de ce sujet est d'utiliser et approfondir les acquis en programmation orientée objet et progammation évènementielle en Python. Tout au long du sujet, les étudiants seront amenés à implémenter des labyrinthes parfaits, des algorithmes de parcours tels que le parcours aléatoire, le parcours de la main gauche, l'algorithme de Trémeaux ou encore l'algorithme de remplissage par diffusion. En dernière partie du projet, il est demandé de développer une interface pour visualiser ces différents parcours sur un labyrinthe utilisé en compétition pour la *micromouse competition* (en 2017 au Japon). Un autre objectif de ce projet est de réfléchir sur les différents algorithmes implémentés, en prouvant quand ils sont capables de trouver une solution, ainsi qu'en les comparant entre eux.

## Environnement virtuel
Ce projet utilise PyQt5 pour visualiser les différents algorithmes de parcours du labyrinthe. Tkinter reste une autre option possible pour construire l'interface humain-machine, mais est fortement déconseillée.

```bash
pip install PyQt5
```

## Example d'interface possible
![Image: UI screenshot](./images/ui_example.png)
