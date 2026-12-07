# Crawler : Crawler : localisation RTLS - Radar - Agent design cartes - Jumeau numérique

![Crawler](img/Crawler.png)

---

## 🎯 Objectifs

Continuer le développement du véhicule autonome de type "Crawler" en intégrant des fonctionnalités avancées de navigation et de perception.

---

## 📋 Tâches Attendues

### 1. Géolocalisation indoor UWB RTLS 

- Installation de d'ancres
- Paramétrage de géolocalisation indoor.
- Intégration à nav2


### 2. Navigation avec Radar 
Le module "Pare-choc avant" contient un radar 60Ghz de référence AWR6843 (équivalent à IWR6843, mais avec la tenue en température pour l'automobile). Il s'agit de faire une preuve de concept de l'usage du radar en situation de conduite du véhicule. Par exemple la caractérisation des piétons. Ce radar est relié à un bus FD-CAN et USB. Un premier PoC est à faire en USB (e.g. https://github.com/kimsooyoung/mmwave_ti_ros). Une version CAN sera ensuite à mettre au point.

Le système devra être intégré à la navigation des Crawler (nav2)


### 3. Redesign carte avec pipeline agentique 

L'idée est de créer plusieurs agents locaux permettant de designer et pré-commander des cartes électronique avec leur boitier. Le PoC se fera sur une carte du Crawler.

2 méthodes possibles :
- Soit à partir de design as a code : tscircuit
- Soit à partir d'un MCP Kicad : KiCAD-MCP-Server (mixelpixx)


### 4. Jumeau numérique du Crawler 
- Jumeau numérique sous Gazebo et/ou Isaac Sim

---

## 🛠️ Technologies Utilisées

### Matériel

- **MDEK1001** : Kit RTLS basé sur module UWB/Bluetooth DMW1001C
- **Radar AWR6843** : Radar 60Ghz automobile
- **Jetson Xavier Orin** : Plateforme de calcul embarquée
- **STM32** : Microcontrôleurs pour les fonctions embarquées
- **Bus CAN** : Communication entre les cartes électroniques

### Logiciels

- **ROS2 Jazzy** : Framework robotique
- **Nav2** : Stack de navigation autonome
- **Gazebo Harmonic** : Simulateur robotique
- **Python, C, C++** : Langages de programmation

---

