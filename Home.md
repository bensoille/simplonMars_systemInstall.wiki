# L'installation d'un _LAMP_ dans une _VM_
Il s'agit ici d'installer les logiciels / services nécessaires pour l'hébergement de multiples sites _web_. On choisit d'utiliser une machine virtuelle, et ainsi se rapprocher de l'architecture réseau typique d'un _cloud_

## Le stack logiciel cible
On se propose d'installer le stack logiciel nécessaire sur l'_OS_ [[Debian|OS Debian]]. Cet _OS_ inclut une foule d'outils qui seront utiles pour la gestion des briques logicielles (_apt_), la gestion des services (_sudo service_), ...
Notre choix de technos s'est porté vers le _stack LAMP_, dans la mesure où : 
* c'est un _stack_ très répandu dans l'industrie
* on dispose via ce _stack_ : 
    * d'un service _web_ (**[[apache2|Serveur Web apache2]]**)
    * d'un langage de programmation côté serveur (**[[PHP|PHP]]**)
    * d'un service de bases de données (**MySQL**)
    * d'une interface graphique pour la gestion/manipulation des bases de données (**PhpMyAdmin**)
* l'installation est TRES rapide et facile, puisque tout est automatique grâce à _apt_
![Schéma stack cible complet](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/raw/master/images/schemaStackLAMP.jpg)
Ce stack logiciel sera installé sur un _OS **[[Debian 8|OS Debian]]**_, au sein d'une _VM_ montée dans _**VirtualBox**_
