Projet de développement Web réalisé avec Django (Python).

Membres du projet:
- Corentin Faivre
- Massimo Ferro
- Alexia Montavon

## Description

SousMot est un jeu multijoueur basé sur [Wordle](https://www.nytimes.com/games/wordle/index.html), un jeu ou il faut deviner un mot par tentatives successives, ainsi que le regretté jeu télévisé [Motus](https://fr.wikipedia.org/wiki/Motus_(jeu_t%C3%A9l%C3%A9vis%C3%A9)), jeu au quel deux équipes s'affrontaient dans le but de deviner le plus de mot possible.

Wordle est uniquement en mode "solo", où le joueur devine un mot par jour. L'idée ici est d'ajouter une composante multijoueur avec 3 modes différents :
- **Time Attack** : Chaque joueur a un temps définie pour trouver le plus de mots possible. Le joueur ayant trouvé le plus de mots gagne.
- **Par tour** : La partie fonctionne par round (un round correspond à un mot à trouver, il y en a 5 à 6) et le but et de trouver le mot le plus vite possible. A la fin du round, les joueurs sont classés par le temps pour trouver et reçoivent des points en conséquence. A la fin de la partie, Le joueur avec le plus de point, gagne.
- **Solo** : Un wordle standard où le joueur joue seul et devine des mots.

### Création d'utilisateur

Les joueurs ne sont pas obligés de créer un compte pour créer une partie. Ils ne bénéficiront cependant pas des dictionnaires personnalités et de l'historique des parties.

## Objectifs

### Primaires
- Mode solo
- Mode multijoueur time attack
- Mode multijoueur par tour
- Définition de paramètres de partie
    - Choix du nombre de lettre
    - Choix du temps de partie (time attack)
    - Choix du nombre de mots a deviner (round) (par tour)
### Secondaires
- Dictionnaires personalisés
- Historique des parties (relation N à N)
    - Victoire - Défaite contre un utilisateur
    - Victoire - Défaite total et par mode
    - Mots découverts en solo
- Multi-langue