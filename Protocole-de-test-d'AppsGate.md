# Objectif du protocole:
Détecter les régressions afin de valider chaque nouvelle version importante.

# Phases du protocole:
## 1. Réaliser les branchements et connexions pour faire fonctionner l'application et la communication entre cette dernière et les équipements:
à décrire avec précision pour:
le raspberry, la box internet, le dongle wifi, le dongle EnOcean, les éléments "media" (pour services media), les différents câbles (HDMI, Ethernet)

## 2. Appairer les équipements:
Aller sur http://..........:8080/chmi/index.html#
### a) Appairer les capteurs EnOcean:
depuis l'interface d'appairage, cliquer sur la "tuile" EnOcean" puis la tuile "Toggle Pairing" -> l'état passe en ON sur la tuile à droite
- Capteur de température: retirer le capuchon à l'arrière et appuyer 2 secondes sur le bouton
- Capteur de contact: retirer le capuchon à l'arrière et appuyer 2 secondes sur le bouton
- Interrupteur à carte: insérer une carte: une nouvelle tuile jaune apparaît en haut à droite -> choisir le bon type d'équipement et valider
- Interrupteur: appuyer sur un des bouton: une nouvelle tuile jaune apparaît en haut à droite -> choisir le bon type d'équipement et valider

### b) Appairer les effecteurs
- Prise pilotable: brancher la prise puis, avec l'interface d'appairage activée (voir ci-dessus), appuyer sur le bouton de la prise (préciser où il est selon le modèle)
- Ampoules HUE (vérifier que chaque ampoule est bien vissée sur une lampe et que la lampe est alimentée en courant): 

### c) Terminer l'appairage des équipements
Cliquer de nouveau sur la tuile "Toggle Pairing" -> l'état indiqué à droite est à Off

## 3. Configurer les services
- Service mail:
- Service météo:
- Service media:

## 4. Interagir avec l'application (en mode télécommande)
### Créer des Lieux de vie
### Editer le nom et la localisation des équipements (et services)
## 5. Ecrire des programmes
### a) Créer un programme avec une instruction "Si"
### b) Créer un programme avec une instruction "Tant que "
### c) Créer un programme avec une instruction "Lorsque"
### d) Créer un programme avec plusieurs types d'instruction: à décrire (JR)