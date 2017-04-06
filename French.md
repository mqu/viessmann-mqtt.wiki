# Viessmann-mqtt

## description

`Viessmann-mqtt` est une application écrite en Ruby qui vous permettra : 
* de collecter tout ou partie des informations disponibles sur votre chaudière Viessmann par l'intermédiaire d'une interface [Optolink](http://easydomoticz.com/forum/viewtopic.php?t=1955) : nombreux modèles existants
* d'afficher ces informations sur des tableaux de bord graphique (dashboard)
* de contrôler le fonctionnement de votre chaudière à distance (Smartphone ou Web).

![Cayenne Dashboard](https://raw.githubusercontent.com/mqu/viessmann-mqtt/master/docs/cayenne-dashboard-viessmann-heater.png =450x)

<img src="https://github.com/favicon.ico" width="48">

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
  * (4) : le serveur MQTT est accessible sur Internet et permet la mise en place de tableau de bord (dashboard) gràce à l'utilisation d'applications génériques compatibles MQTT : [Android](https://play.google.com/store/search?q=mqtt%20dashboard&c=apps&hl=fr)

## installation

## configuration

## exploitation

## variables MQTT

## liens
