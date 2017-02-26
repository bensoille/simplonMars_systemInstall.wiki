# L'installation d'un _LAMP_ dans une _VM_
Il s'agit ici d'installer les logiciels / services nécessaires pour l'hébergement de multiples sites _web_. On choisit d'utiliser une machine virtuelle, et ainsi se rapprocher de l'architecture réseau typique d'un _cloud_

## Le stack logiciel cible
On se propose d'installer le stack logiciel nécessaire sur l'_OS_ **[[Debian|OS Debian]]**. Cet _OS_ inclut une foule d'outils qui seront utiles pour la gestion des briques logicielles (_apt_), la gestion des services (_sudo service_), ...
Notre choix de technos s'est porté vers le _stack LAMP_, dans la mesure où : 
* c'est un _stack_ très répandu dans l'industrie
* on dispose via ce _stack_ : 
    * d'un service _web_ (**[[apache2|Serveur Web apache2]]**)
    * d'un langage de programmation côté serveur (**[[PHP|PHP]]**)
    * d'un service de bases de données (**[[MySQL|MySQL]]**)
    * d'une interface graphique pour la gestion/manipulation des bases de données (**[[PhpMyAdmin|PhpMyAdmin]]**)
* l'installation est TRES rapide et facile, puisque tout est automatique grâce à _apt_
![Schéma stack cible complet](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/raw/master/images/schemaStackLAMP.jpg)
Ce stack logiciel sera installé sur un _OS **[[Debian 8|OS Debian]]**_, au sein d'une _VM_ montée dans _**VirtualBox**_. Cette architecture est typique de ce qu'on appelle aujourd'hui le _cloud_

## La virtualisation
Le stack logiciel décrit ci-dessus va être installé à l'intérieur d'un conteneur hermétique, qu'on appelle une machine virtuelle. Cette _VM_ se comporte comme un ordinateur physique sur lequel on aurait installé un _OS_ (windaube, Linux, BSD, solaris, MacOS, ...). La _VM_ est gérée par un _hyperviseur_, on a choisi **[[virtualbox|VirtualBox]]**    
 
Cette _VM_ sera gérée et démarrée par _virtualbox_ dans une simple fenêtre sur la machine hôte.
On crée autant de _VMs_ que nécessaire (dans la limite de la _RAM_ de la machine hôte).    

Dans la terminologie, on distingue : 
* le système **hôte** ; c'est votre machine, sur laquelle vous installez _virtualbox_ et grâce auquel vous démarrez les _systèmes virtuels_ ; probablement _ubuntu_ 
* les systèmes **virtuels** qui sont démarrés dans des fenêtres du système hôte ; c'est le système sur lequel on va monter notre _stack LAMP_ ; Debian 8    

![Virtualbox Stack schema](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackVBox.jpg)    

# L'environnement de développement

## Les fonctionnalités du développeur en herbe    
Dans un environnement professionnel, on doit pouvoir modifier et éxécuter des fichiers _php_ en permanence, et surtout **en évitant** de :    
* écraser le travail des autres collaborateurs
* introduire des bugs dans l'éventuel site en production
* exposer sur internet les nouvelles fonctionnalités en cours de développement    

De plus, **on a besoin** d'outils qui nous permettront de : 
* comprendre très précisément les contextes d'éxécution de nos scripts _php_
* produire du code _cohérent_
* versionner notre travail, comme d'habitude avec _git_

De fait on a besoin de quelques outils supplémentaires, pour installer l'environnement complet qui permettra de travailler au mieux.

Les **deux fonctionnalités principales** dont on a besoin sont :    

1. un plugin pour dupliquer les sources _php_ locales vers notre VM qui servira les scripts avec son _apache_    
1. un _debugger php_ pour faire du pas à pas dans nos scripts _php_    

## Ajout d'un procédé de duplication des sources    


## Ajout d'un debugger PHP    

## L'architecture cible    


## How To
* [[Une procédure détaillée de l'installation de VirtualBox sur le système hôte|HowTo VirtualBox]]    
* [[Une procédure détaillée de l'installation du stack LAMP|HowTo LAMP]]    
* [[Une procédure détaillée pour la création de virtual hosts dans apache|HowTo VHosts]]
* [[Une procédure détaillée pour la réécriture d'URL dans apache|HowTo-URLrewriting]]