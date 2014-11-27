# Objectif du protocole:
Détecter les régressions afin de valider chaque nouvelle version importante.

# Phases du protocole:
## 1. Réaliser les branchements et connexions pour faire fonctionner l'application et la communication entre cette dernière et les équipements:
à décrire avec précision pour:
le mini pc, la box internet, le dongle wifi, le dongle EnOcean, les éléments "media" (pour services media), les différents câbles (HDMI, Ethernet)

## 2. Au besoin, désapparier les équipements:
Ouvrir une fenêtre de console:
-> Contrôle c

RXTXPort:removeEventListener() returning
2014-10-10 11:33:01.301 |      INFO    [PEM-EnOcean]-[PemLauncher]: EnOcean-driver did stopped
2014-10-10 11:33:01.302 |      INFO    [PEM-EnOcean]-[PemLauncher]: EnOcean-driver did stopped

appsgate@appsgatebox01:~/appsgate/appsgate/distributions/complete$ cd conf/
appsgate@appsgatebox01:~/appsgate/appsgate/distributions/complete/conf$ ls
appsgate.obrman.config  daemon                    device           logback.xml
config.properties       defaultMongoDBConfig.cfg  enocean.db.json  watteco
appsgate@appsgatebox01:~/appsgate/appsgate/distributions/complete/conf$ rm enocean.db.json 
appsgate@appsgatebox01:~/appsgate/appsgate/distributions/complete/conf$ cd ..
appsgate@appsgatebox01:~/appsgate/appsgate/distributions/complete$ sh apam

## 3. Appairer les équipements:
Aller sur http://..........:8080/chmi/index.html#

### a) Appairer les capteurs EnOcean:
depuis l'interface d'appairage, cliquer sur la "tuile" EnOcean" puis la tuile "Toggle Pairing" -> l'état passe en ON sur la tuile à droite

Comme l'interface limite le nombre d'éléments appairés affichés, commencer par ceux dont l'appairage nécessite une sélection puis une validation par clic, à savoir les interrupteurs (un bouton et à carte).

- Interrupteur à carte: insérer une carte: une nouvelle tuile jaune apparaît en haut à droite -> dans l'IHM d'appairage, choisir le bon type d'équipement et valider
- Interrupteur: appuyer sur un des bouton: une nouvelle tuile jaune apparaît en haut à droite -> dans l'IHM d'appairage, choisir le bon type d'équipement et valider
- Capteur intérieur de température: retirer le capuchon à l'arrière et appuyer 2 secondes sur le bouton-> l'équipement apparaît directement dans l'IHM de l'application AppsGate
- Capteur extérieur de luminosité et de température: placer 2 secondes l'aimant bleu contre le petit carré noir sur la face supérieure du capteur -> l'équipement apparaît directement dans l'IHM de l'application AppsGate
- Capteur intérieur de luminosité: placer 2 secondes l'aimant bleu contre le petit carré blanc en relief sur le capteur -> l'équipement apparaît directement dans l'IHM de l'application AppsGate
- Capteur de contact: retirer le capuchon à l'arrière et appuyer 2 secondes sur le bouton -> l'équipement apparaît directement dans l'IHM de l'application AppsGate

### b) Appairer les effecteurs
- Prise pilotable: brancher la prise puis, avec l'interface d'appairage activée (voir ci-dessus), appuyer sur le bouton de la prise (préciser où il est selon le modèle) -> l'équipement apparaît directement dans l'IHM de l'application AppsGate
- Ampoules HUE: elles s'appairent automatiquement. Cependant, vérifier que:
    - le pont HUE est branché et en fonctionnement ON (voyants allumés)
    - chaque ampoule est bien vissée sur une lampe
    - chaque lampe est alimentée en courant électrique 

### c) Terminer l'appairage des équipements En Ocean
Cliquer de nouveau sur la tuile "Toggle Pairing" -> l'état indiqué à droite est à Off

### d) Appairer les lecteurs multimédia (dont celui sur la tablette du kit): ouvrir l'application XBMC

## 4. Vérifier l'apparition des services et pour cela, vérifier qu'on est bien sur internet!!!!!!!!!!!!!!!!!!!!
- Service Destinataires mail favoris:
- Service Lieux météo favoris:

## 5. Interagir avec l'application (en mode télécommande)
### Créer des Lieux de vie
### Editer le nom et la localisation des équipements (et services)
## 5. Ecrire des programmes
### a) Créer un programme avec une instruction "Si"
### b) Créer un programme avec une instruction "Tant que "
### c) Créer un programme avec une instruction "Lorsque"
### d) Créer un programme avec plusieurs types d'instruction: à décrire (JR)