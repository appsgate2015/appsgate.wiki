# Configurer les services Google

## 1. Préparer les fichiers de configuration
a. Editer le fichier de configuration de la distribution appsgate
Ouvrir conf/config.properties pour ajouter le chemin vers la configuration des services google : 
`google.configuration.file=conf/google.cfg`

b. Remplir les propriétés de base du fichier de configuration Google
Pour cela, il faut se connecter au site Google Developper's console:
[https://console.developers.google.com/project](https://console.developers.google.com/project)
Aller dans le projet AppsGate -> APIs & Auth -> Credentials.

Paramètres initiaux de configuration google.cfg :

`client_id=XXXXXXXXXX
client_secret=YYYYYYYYYYY
key=ZZZZZZZZZZZ
scope=AAAAAAA BBBBBBB CCCCCC ...`

_client_id_ et _client_secret_ sont issus des paramètres d'une **Client ID for native application**
_key_ est l'API Key issue de _Public API Access_

A noter concernant les _scopes_, ce sont les autorisations que l'on demande à l'utilisateur de donner. Ils sont relatifs aux API des applications google et séparés par un espace, par exemple pour le service d'agenda (Google Calendar) :
https://www.googleapis.com/auth/calendar.readonly Accès en lecture à l'agenda
https://www.googleapis.com/auth/calendar Accès en écriture à l'agenda

Il faut donc ajouter la ligne suivante :
`scope=https://www.googleapis.com/auth/calendar.readonly https://www.googleapis.com/auth/calendar`

## 2. Lancer la distribution
Une instance Apam du service AppsgateGoogleAdapterImpl devrait être présente, taper help en ligne de commande pour obtenir la liste des commandes disponibles.
Notamment :
* google:authDevice
* google:getAccessCode
* google:getDeviceAuthCode
* google:loadConfiguration
* google:showConfiguration
* google:storeConfiguration


## 3. Vérifier/Editer la configuration initiale
Si vous entrez la commande `showConfiguration`, vous dévriez avoir la sortie suivante :
`client_secret=YYYYYYYYYYY
key=ZZZZZZZZZZZ
google.configuration.file = conf/google.cfg
scope=AAAAAAA BBBBBBB CCCCCC ...
client_id=XXXXXXXXXX
Initial configuration properties are defined (but may be not valid)
Configuration is not complete (missing refresh token ?)
`

Si vous n'avez pas la ligne Initial _configuration properties are defined (but may be not valid)_, corrigez le fichier de configuration.
Pour charger une configuration, utiliser la commande `loadConfiguration conf/google.cfg`

## 4. Obtenir des paramètres d'authentification pour la Box
Utilisez la commande `getDeviceAuthCode` suivi des scopes souhaités. 
Par exemple, `getDeviceAuthCode https://www.googleapis.com/auth/calendar.readonly https://www.googleapis.com/auth/calendar`

Si les paramètre de configuration initiaux sont valides et que la Box accède à Internet vous obtiendrez la réponse suivante :
`Request success, response : {"interval":5,"device_code":"4/ZOgztNRAG7yY6xV9YpQAuDMQm_Sw","verification_url":"https://www.google.com/device","user_code":"8q2pr469","expires_in":1800}`
`Please connect to : https://www.google.com/device`
`and enter user code : 8q2pr469`
`When Authorization granted, use device code : 4/ZOgztNRAG7yY6xV9YpQAuDMQm_Sw to get an access code`

