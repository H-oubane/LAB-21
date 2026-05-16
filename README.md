#  LAB 21 SensorLab - Application Android de Capteurs

## Description
Application Android qui exploite les capteurs embarques d'un smartphone pour afficher, visualiser et analyser les donnees en temps reel.

## Fonctionnalites

### 1. Liste des capteurs
Affiche tous les capteurs disponibles avec leurs caracteristiques :
- Nom et fabricant
- Type et resolution
- Consommation energetique
- Plage de mesure maximale
- Vitesse d'acquisition

### 2. Capteurs environnementaux
- Temperature ambiante
- Humidite relative
- Proximite
- Champ magnetique

Chaque capteur affiche un graphique en temps reel de l'evolution des mesures.

### 3. Capteurs de mouvement
- Accelerometre (axes X, Y, Z)
- Gravite
- Gyroscope (rotation en radians par seconde)

### 4. Fonctionnalites avancees
- Compteur de pas (depuis le dernier redemarrage et par session)
- Boussole numerique (direction en degres)
- Reconnaissance d'activite (marche, saut, position stable)

## Architecture Technique

### Structure du projet
- fragments/ - Ensemble des ecrans de l'application
- utils/ - Classes utilitaires (formatage des donnees)
- views/ - Composants graphiques personnalises

### Technologies utilisees
- Java
- SensorManager API
- Fragments pour la navigation
- Canvas pour les graphiques temps reel


## Utilisation

1. Naviguer via le menu en haut de l'ecran
2. Selectionner un capteur
3. Observer les valeurs en temps reel et le graphique


## Compatibilite

L'application fonctionne sur :
- Smartphones Android physiques (tous capteurs reels)
- Emulateur Android Studio (capteurs virtuels configurables)
- Emulateur Genymotion (capteurs limites)

En l'absence de capteur reel, une simulation est automatiquement activee.

## Demonstration

https://github.com/user-attachments/assets/065cd6b5-fa00-464a-991f-1a1337c6f9a4

---

La video montre le fonctionnement de l'application sur un telephone reel avec :
- Navigation dans le menu
- Affichage des capteurs disponibles
- Visualisation des graphiques en temps reel
- Test de l'accelerometre et de la boussole
- Compteur de pas et reconnaissance d'activite

## Auteur
**H-oubane**
