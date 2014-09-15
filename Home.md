Appsgate project wiki 

# Déploiement chez Alex
Dans le sac, prévoir de mettre ensemble les éléments liés au Rapsberry (HDMI, alimentation, clef enOcean).
Prévoir de fournir une multiprise (Rapsberry, Hue, Tablette à charger).
Prévoir des culot adaptateurs pour les ampoules Hue.

Trouver un moyen facile de communiquer l'adresse du serveur... là je dois lancer l'explorateur UPnP...

Fournir un clavier et une souris pour les connecter au Rapsberry ???

Le serveur AppsGate n'est pas détecté par l'UPnP, je ne connais du coup pas son adresse, obligé d'allumer la TV pour savoir ce qui se passe dessus... Dommage pour moi il est en mode veille du coup je ne vois rien => Obligé de le débrancher/rebrancher. Ca démarre, j'arrive à l'écran d'accueil mais sans clavier ni souris pas facile de déterminer l'adresse ni de savoir si le service est lancé.

C'est en passant par l'interface de ma box orange que j'arrive à trouver l'adresse du rapsberry qui a le bon gout de se dénommer rapsberry : 192.168.1.17  Manque de bol l'adresse ne suffit pas, il me faut trouver le numéro de port qui n'est pas 80 on dirait. Ni 8080, ni 8090, ok je vais fouiller dans le wiki, section généralité j'en déduis que l'adresse doit être : http://192.168.1.17:8080/CHMI/index.html
  Sauf que non en fait... aïe là je vais vraiment être coincé.

-----
Vu avec Kouzma, AppsGate ne se lance pas automatiquement au démarrage dans la version que j'ai, il faut que je passe par SSH pour le lancer automatiquement. Login : "pi" et mot de passe : "raspberry", ça se connecte... Pour lancer ensuite AppsGate taper : ""

`pi@raspberrypi ~ $ cd ./appsgate/distributions/complete/
pi@raspberrypi ~/appsgate/distributions/complete $ ./apam

____________________________
Welcome to Apache Felix Gogo

g! g! ^CMyCtrlPoint(...), force research renewal set : 240
researchRenewal()
researchRenewal(), Setting time stamp 1410792542881
[ERROR] null:null : Cannot register the Factory service with the bundle context of the bundle 36 - the bundle is in the state 16
[ERROR] null:null : Cannot register the Factory service with the bundle context of the bundle 36 - the bundle is in the state 16
[ERROR] null:null : Cannot register the Factory service with the bundle context of the bundle 36 - the bundle is in the state 16
[ERROR] null:null : Cannot register the Factory service with the bundle context of the bundle 36 - the bundle is in the state 16
[ERROR] null:null : Cannot register the Factory service with the bundle context of the bundle 36 - the bundle is in the state 16
[ERROR] null:null : Cannot register the Factory service with the bundle context of the bundle 36 - the bundle is in the state 16
[ERROR] null:null : Cannot register the Factory service with the bundle context of the bundle 36 - the bundle is in the state 16
^C
pi@raspberrypi ~/appsgate/distributions/complete $
`



---- 
Vu avec Kouzma, Mongo ne démarre pas non plus, je doit débrancher le Raspberry et le rebrancher, nouvel essai...
Pour démarrer Mongo il faut être super user, mais échec au lancement 
`pi@raspberrypi ~ $ sudo /etc/init.d/mongod start
[FAIL] Starting database: mongodb failed!
pi@raspberrypi ~ $
`

Il faut débloquer MongoDB en effaçant le répertoire /var/lib/mongodb : 
`pi@raspberrypi ~ $ ls /var/lib/mongodb/
ContextHistory.0  ContextHistory.ns  TraceHistory.0  TraceHistory.ns
ContextHistory.1  mongod.lock        TraceHistory.1
pi@raspberrypi ~ $ sudo rm -r /var/lib/mongodb/*
`

puis `sudo /etc/init.d/mongod start &`
puis `cd ./appsgate/distributions/complete/`
puis './apam'
r
Note : Il faut attendre 5 bonnes minutes pour que tout démarre bien...

Dans une autre session SSH, taper :
`http-server ~/appsgate/sources/appsgate-client -p 8081`

