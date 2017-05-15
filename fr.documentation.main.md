# Viessmann-mqtt

## description

`Viessmann-mqtt` est une application écrite en Ruby qui vous permettra : 
* de collecter tout ou partie des informations disponibles sur votre chaudière Viessmann par l'intermédiaire d'une interface [Optolink](http://easydomoticz.com/forum/viewtopic.php?t=1955) : nombreux [modèles](https://translate.google.com/translate?sl=de&tl=fr&js=y&prev=_t&hl=fr&ie=UTF-8&u=http%3A%2F%2Fopenv.wikispaces.com%2FGer%25C3%25A4te&edit-text=) existants ; attention, les références des LED infrarouge sont importantes (en particulier pour le spectre de fréquence)
* d'afficher ces informations sur des tableaux de bord graphique (dashboard)
* de contrôler le fonctionnement de votre chaudière à distance (Smartphone ou Web).

<img src="https://raw.githubusercontent.com/mqu/viessmann-mqtt/master/docs/cayenne-dashboard-viessmann-heater.png" width="450">

<img src="https://raw.githubusercontent.com/mqu/viessmann-mqtt/master/docs/android-mqtt-dashboard.png" alt="Android Dashboard" width=250 />

## architecture

* `Viessmann-mqtt` est organisé autour d'une [architecture](https://github.com/mqu/viessmann-mqtt/blob/master/docs/viessmann-mqtt-architecture.png) modulaire dont le coeur est un serveur `MQTT`.
* le serveur (daemon) `vitalk` assure l'interface entre la chaudière et l'environnement Linux : 
  * il implémente le protocole P300 ;
  * actuellement fonctionnel uniquement pour les chaudières de type Vitodens 200 (20CB)
  * l'interface est physiquement établie via un adaptateur infra-rouge associée à un adaptateur USB-TTL ;
  * ce serveur répond habituellement aux requêtes via l'interface TCP:3083
  * la [version](https://github.com/mqu/vitalk) utilisée pour ce projet est une version spécifique traduite en anglais avec ajout de commande de type raw-read et raw-write permettant de lire et écrire n'importe quelle adresse du contrôleur de la chaudière.
* un ensemble de scripts Ruby permettent : 
  * (1) : de publier périodiquement les principales valeurs de la chaudière (température, mode de fonctionnement, puissance) sur un serveur MQTT
  * (2) : les valeurs (commandes et consignes) modifiées sur le serveur MQTT sont réinjectées vers la chaudière
  * (3) : afin de mesurer la consommation de gaz, par heure, par jour, par semaine et par mois, la consommation est mesurée périodiquement et la valeur moyenne est inscrite dans une base de données `Sqlite`
  * (4) : le serveur MQTT est accessible sur Internet et permet la mise en place de tableau de bord (dashboard) grâce à l'utilisation d'applications génériques compatibles MQTT : [Android](https://play.google.com/store/search?q=mqtt%20dashboard&c=apps&hl=fr), [Cayenne](https://mydevices.com/)

<img src="https://raw.githubusercontent.com/mqu/viessmann-mqtt/master/docs/viessmann-mqtt-architecture.png" alt="Android Dashboard" width=650 />

## prérequis techniques
* une chaudière [Viessmann compatible](https://translate.google.com/translate?sl=de&tl=fr&js=y&prev=_t&hl=fr&ie=UTF-8&u=http%3A%2F%2Fopenv.wikispaces.com%2FGer%25C3%25A4te&edit-text=) avec le protocole P300, et de préférence dont le type est 20CB
* un adaptateur Optolink de fabrication artisanale ou fabriqué sur mesure : évitez le matériel proposé à la vente par Viessmann pour un prix très élevé et qui ne permet pas d'avoir le controle sur la solution finale.
* un ordinateur de type RaspberryPI de préférence ; un PC fera aussi l'affaire
* un environnement Linux (Raspbian, Debian, Ubuntu de préférence).
* une connexion Internet avec une box permettant de rendre une partie de votre réseau informatique accessible sur Internet

## installation

dépendances logicielles : 

```
sudo apt-get install ruby ruby-sqlite3 mosquitto mosquitto-clients
sudo gem install mqtt
```
configuration : 

```
# permet de disposer des droits de lecture écriture
# sur les devices USB de type serial
sudo usermod -aG dialout $(whoami)

# mot de passe pour le serveur MQTT (mosquitto)
sudo mosquitto_passwd -c /etc/mosquitto/passwd user

# configuration du serveur MQTT
sudo cat >> /etc/mosquitto/mosquitto.conf << EOF
allow_anonymous false
password_file /etc/mosquitto/passwd
EOF

sudo service mosquitto restart

# démarrage du service
$USER=XXXXXX
cat >> /etc/rc.local << EOF
( sleep 1 ; sudo -u $USER viessmann-mqtt start)&

EOF

```

installation de viessmann-mqtt

``` 
cd $HOME
git clone https://github.com/mqu/viessmann-mqtt/
cd viessmann-mqtt
chmod +x viessmann-mqtt

# install packages : ruby, sqlite, gems
viessmann-mqtt sysinstall 

# download and install vitalk (not mandatory if 
# running on raspbian : vitalk binary is given in package) 
viessmann-mqtt install

# create mandatory directories
./viessmann-mqtt init
```

commandes de base concernant le service :
```
./viessmann-mqtt start
./viessmann-mqtt status
./viessmann-mqtt stop
./viessmann-mqtt restart
```

## configuration

## exploitation

## variables MQTT

les variables publiées et accessibles sur le serveur MQTT sont les suivantes : 
* les sont organisées par catégories (températures, consignes, modes de fonctionnement)
* certaines sont accessibles en lecture seule
* d'autres sont aussi accessibles en écriture (consignes, modes) : */data/settings/*
* la racine de l'emplacement (path) des variables est configurable (etc/viessmann.yaml)
* le serveur MQTT enregistre chaque valeur : elles sont mises a jour uniquement lorsque nécessaire (modification)
* la commande `mosquitto_sub` permet de les lister très simplement :
* le nommage des variables est en principe explicite
* toute variable qui n'est pas présente dans cette liste n'est pas publiée sur le serveur MQTT ; il est possible de compléter cette liste ponctuellement. Pour cela il faut connaitre l'[adresse](https://github.com/mqu/viessmann-mqtt/blob/master/docs/vitotronic-200-addresses.pdf) associée à la variable sur le controleur de la chaudière et son format.

```
marc@banana:~ $ mosquitto_sub -h localhost -v -u 'user' -P 'your-password'  -t '#'
v1/home/objects/viessman/data/temp/indoor 18.3
v1/home/objects/viessman/data/temp/outdoor 14.8
v1/home/objects/viessman/data/temp/boiler 50
v1/home/objects/viessman/data/temp/hot-water 43
v1/home/objects/viessman/data/temp/gaz 24
v1/home/objects/viessman/data/stats/kwh/yesterday 20.61
v1/home/objects/viessman/data/stats/kwh/this-month 64.32
v1/home/objects/viessman/data/stats/kwh/last-week 47.78
v1/home/objects/viessman/data/stats/kwh/today 0.73
v1/home/objects/viessman/data/stats/kwh/this-week 21.92
v1/home/objects/viessman/data/stats/price/yesterday 1.09
v1/home/objects/viessman/data/stats/price/this-month 3.42
v1/home/objects/viessman/data/stats/price/last-week 2.54
v1/home/objects/viessman/data/stats/price/today 0.04
v1/home/objects/viessman/data/stats/price/this-week 1.16
v1/home/objects/viessman/data/stats/valve/value 3.0
v1/home/objects/viessman/data/stats/heater-power 0
v1/home/objects/viessman/data/settings/power/value 2.0
v1/home/objects/viessman/data/settings/power/mode 1
v1/home/objects/viessman/data/settings/eco-mode 0
v1/home/objects/viessman/data/settings/temp/hot-watter 50.0
v1/home/objects/viessman/data/settings/temp/room/normal 17.0
v1/home/objects/viessman/data/settings/temp/room/low 14.0
v1/home/objects/viessman/data/settings/party-mode 0.0
v1/home/objects/viessman/data/settings/echo-mode 0
```

## liens

forums : 
* [Bricozone](https://www.bricozone.fr/t/interface-vitodens-200-avec-raspberry-pi.14671/page-9)
* http://easydomoticz.com/forum/viewtopic.php?f=17&t=1955

## TODO
* rendre l'application compatible avec plus de [types](https://translate.google.com/translate?sl=de&tl=fr&js=y&prev=_t&hl=fr&ie=UTF-8&u=http%3A%2F%2Fopenv.wikispaces.com%2FGer%25C3%25A4te&edit-text=) de chaudières.
* gestion des process-group
* documentation monit pour relance en cas de déconnexion USB
* configuration MQTT en SSL avec certificat Lets'Encrypt.
* interfaçage avec Jeedom, Domoticz, OpenHAB, ... ; relève probablement et principalement de la documentation.
