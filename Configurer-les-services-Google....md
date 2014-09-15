# Configurer les services Google

## 1. Préparer les fichiers de configuration
a. Editer le fichier de configuration de la distribution appsgate
Ouvrir conf/config.properties pour ajouter le chemin vers la configuration des services google : 
`google.configuration.file=conf/google.cfg`

b. Remplir les propriétés de base du fichier de configuration Google
Pour cela, il faut se connecter au site Google Developper's console:
[https://console.developers.google.com/project](https://console.developers.google.com/project)
Aller dans le projet AppsGate -> APIs & Auth -> Credentials.

Il faudra utiliser les paramètres d'une **Client ID for native application** pour remplir le fichier de configuration google.cfg :

`client_id=XXXXXXXXXX`
`client_secret=YYYYYYYYYYY`
`scope=AAAAAAA BBBBBBB CCCCCC ...`

A noter concernant les _scopes_, ce sont les autorisations que l'on demande à l'utilisateur de donner. Ils sont relatifs aux API des applications google et séparés par un espace, par exemple pour le service d'agenda (Google Calendar) :
https://www.googleapis.com/auth/calendar.readonly Accès en lecture à l'agenda
https://www.googleapis.com/auth/calendar Accès en écriture à l'agenda

Il faut donc ajouter la ligne suivante :
`scope= https://www.googleapis.com/auth/calendar.readonly https://www.googleapis.com/auth/calendar `

## 2. Lancer la distribution



