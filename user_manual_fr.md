# Manuel utilisateur

## Prérequis

Ce projet nécessite le matériel décrit dans la section Matériel et l'IDE Arduino version 1.6.2 minimum.

## Installation

1. [Brancher le matériel](hardware) et téléverser le code source sur une carte Arduino Uno
1. Placer le sensor de droite à l'extérieur et le sensor de gauche à l'intérieur
1. Brancher le ventilateur sur la plaque d'expérimentation
1. Alimenter la carte Arduino avec un transformateur 12V DC

## Description des boutons

Trois boutons permettent d'interagir. De gauche à droite, la fonction de ces boutons est la suivante :

1. Bouton "Mode" button : Sélectionne la fonction à afficher et / ou à définir
1. Bouton "+" : sélectionne l'élément suivant d'une liste ou augmente une valeur
1. Bouton "-" : sélectionne l'élément précédent d'une liste ou diminue une valeur


## Démarrage

Au démarrage, le contrôleur prend quelques secondes pour initialiser les capteurs de température, lire la configuration et les données statistiques stockées dans la mémoire persistante (EEPROM) de l'Arduino. Pour réinitialiser la configuration aux valeurs par défaut et effacer les statistiques, il faut appuyer sur le bouton "Mode" durant le temps du démarrage.

## Allumer l'écran LCD

Pour allumer l'écran  lorsqu'il est éteint, presser l'un des trois boutons.

## Description des modes

En pressant le bouton "Mode", le contrôleur donne accès à différentes fonctions décrites dans les sections suivantes.

### Affichage de la température actuelle

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode0.jpg)

Par défaut, l'écran LCD affiche 3 températures en temps réel :
* A droite de la première ligne : la température du thermostat (°C) qui correspond à la température désirée à l'interieur
* A gauche de la deuxième ligne : la température intérieure (°C)
* A droite de la deuxième ligne : le température extérieure (°C)

Plusieurs options sont disponibles via les boutons "+" et "-" :

**Une pression sur les boutons "+" ou "-"** permet d'afficher les températures minimum et maximum intérieur et extérieur depuis la dernière mise en route du controleur.

**Une pression simultanée sur les boutons "+" et "-"** efface réinitialise les températures minimum et maximum.

### Affichage des statistiques des températures moyennes

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode1.jpg)

Les moyennes des températures intérieures et extérieures sont calculées pour un pas de temps donné. Ce mode affiche ces températures moyennes pour les 50 derniers pas de temps écoulés. Chaque pas de temps s'affiche automatiquement mais les boutons "+" et "-" permettent de naviguer entre ces valeurs.

### Affichages des statistiques de fonctionnement du ventilateur

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode2.jpg)

A l'instar des statistiques des températures moyennes, ce mode affiche le nombre de mise en route et le temps de fonctionnement du ventilateur pour les 50 derniers pas de temps écoulés.

### Définition de la température du thermostat

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode3.jpg)

Ce mode définit la température intérieure désirée. Utiliser les boutons "+" et "-" pour changer cette valeur par pas de 0.5°C.

### Définition de l'écart minimum de température intérieur-extérieur pour démarrer le ventilateur

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode4.jpg)

Utiliser les boutons "+" et "-" pour changer cette valeur par pas de 0.5°C.

### Définition de la temporisation du ventilateur

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode5.jpg)

Utiliser les boutons "+" et "-" pour définir le temps d'attente minimum entre deux arrêt/démarrage du ventilateur. Le temps minimum est de 30 secondes, il n'y a pas de limitation pour le temps maximum.

Une pression simultanée des boutons "+" et "-" buttons provoque un démarrage ou un arrêt manuel du ventilateur (tout dépend de son état lors de la pression des boutons).

### Temporisation de l'écran LCD

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode6.jpg)

Définit le temps d'inactivité nécessaire pour éteindre automatiquement l'écran LCD.Le temps minimum est de 30 secondes, il n'y a pas de limitation pour le temps maximum.

### Définition du pas de temps de stockage des statistiques

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode7.jpg)

Définit le pas de temps utilisé pour le calcul et le stockage des statistiques de température et de fonctionnement du ventilateur. Le temps minimum est de 30 secondes, il n'y a pas de limitation pour le temps maximum.