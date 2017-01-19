# L'installation d'un _LAMP_ dans une _VM_
Il s'agit ici d'installer les logiciels / services nécessaires pour l'hébergement de multiples sites _web_. On choisit d'utiliser une machine virtuelle, et ainsi se rapprocher de l'architecture réseau typique d'un _cloud_

## Le stack logiciel cible
Notre choix de technos s'est porté vers le _stack LAMP_, dans la mesure où : 
* c'est un stack très répandu dans l'industrie
* on dispose via ce _stack_ : 
    * d'un service web (**apache2**)
    * d'un langage de programmation côté serveur (**PHP**)
    * d'un service de bases de données (**MySQL**)
    * d'une interface graphique pour la gestion/manipulation des bases de données (**PhpMyAdmin**)
* l'installation est TRES rapide et facile, puisque tout automatique grâce à _apt_

Ce stack logiciel sera installé sur un _OS **Debian8**_, au seib d'une _VM_ montée dans _**VirtualBox**_