# L'installation d'un environnement de développement sur _LAMP+xdebug_ dans une _VM_
Il s'agit ici d'installer les logiciels / services nécessaires pour l'hébergement de multiples sites _web_. On choisit d'utiliser une machine virtuelle, et ainsi se rapprocher de l'architecture réseau typique d'un _cloud_.    
On a besoin de permettre l'éxécution en pas à pas des scripts _PHP_.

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
* créer des dossiers de _projets_, qui permettront de configurer les dossiers séparément, et surtout une seule fois
* comprendre très précisément les contextes d'éxécution de nos scripts _php_
* produire du code _cohérent_
* versionner notre travail, comme d'habitude avec _git_
* travailler dans un environnement au plus proche de celui disponible sur le serveur où on va déployer notre site ; éventuellement même en utilisant le même nom de domaine final

De fait **Sur la machine locale**, on va augmenter l'éditeur de texte, pour qu'il fournisse les fonctionnalités de base d'un IDE. Voir [la définition d'un IDE sur wikipedia](https://fr.wikipedia.org/wiki/Environnement_de_développement). Les **deux fonctionnalités principales** dont on a besoin sont :    

1. un plugin pour dupliquer les sources _php_ locales vers notre VM qui servira les scripts avec son _apache_    
1. un _debugger php_ pour faire du pas à pas dans nos scripts _php_    

## Les dossiers de _projet_
Dans l'éditeur de texte, on a besoin de définir des _dossiers de projets_, pour isoler chaque appli ou site web sur lesquels on est amené à travailler. Chacun de ces projets aura des informations de configuration qui lui sont propres, comme l'adresse des sources distantes, les credentials pour s'y connecter, etc...    
Vous aurez ainsi de multiples projets configurés dans votre _IDE_, qui seront autant de sites ou applis sur lesquels vous aurez agi.

## Ajout d'un procédé de duplication des sources    
Les fichiers _php_ qu'on va éditer pour développer le projet se trouvent physiquement sur la machine locale.    
A contrario, les fichiers _php_ qui seront exécutés pour tester le code en cours de développement seront dans une machine virtuelle, qui dispose de ses propres services web et de bases de données.   

**On écrit sur la machine locale, on teste dans la VM**. Ces fichiers doivent **être strictement identiques** de part et d'autre, sous peine d'aboutir à des incompréhensions... (Mais où est passée ma modife ??)   

On pourrait assurer la synchronisation de ces fichiers _à la main_ ; en envoyant le fichier modifié, à chaque écriture, via scp. Possible, mais de toute évidence source d'erreurs et d'oublis.    
Il existe heureusement une foule de _plugins_ qui vont assurer cette synchro. En effet cette technique est extrêmement répandue, en raison des nombreux avantages qu'elle présente.    

La synchronisation est configurée projet par projet dans l'_IDE_

## Ajout d'un debugger PHP    
Ecrire du code _php_ sans _debugger_ revient à naviguer en mer, de nuit et dans le brouillard : on suppose qu'on connait l'environnement parce qu'on a des cartes marines, mais on n'a aucune idée d'éventuels obstacles flottants ou d'autres navires qui feraient route collision.    

On a besoin d'éxécuter nos productions en pas à pas, et ainsi inspecter l'état des variables, du stack, etc... **en cours d'éxécution**. Cette technique permet de produire au plus vite, un code cohérent et assez optimal.    

Pour le langage _php_, au sein d'_apache_, la fonctionnalité de debugger est fournie sous forme d'une architecture client/serveur :    
* on ajoute à _php_ / _apache_ dans la VM un paquet qui tiendra lieu de client    
* on ajoute à notre éditeur de texte un plugin qui tiendra lieu de serveur de debug    

 Ici le serveur de debug (le plugin installé dans notre éditeur de texte sur la machine locale) reçoit des _messages_ depuis **[[le module xdebug installé sur le php de la VM|PHP#le-debugger-xdebug]]**.    

Hélas, le serveur de debug est configuré globalement, ce qui oblige à une rigueur d'organisation des sources php de part et d'autre. Sinon, il faudra adapter le _path map_ à chaque switch d'un projet à l'autre.

## L'architecture cible    
On vise, au sein de la VM, l'architecture suivante :    
![Archi cible dans la VM](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackLAMPxdebug.jpg)

Cette VM expose les fonctionnalités utiles à l'éxécution des scripts _php_, et permet éventuellement de faire du pas à pas, si du côté du client web on a installé les fonctionnalités idoines.    

La VM représentée ci-dessus constitue le _service_ final, tel qu'il sera déployé au moment voulu. Cette VM fait partie du schéma d'archi suivant, du point de vue de la machine hôte :    

![Schéma archi IDE xdebug en VM total](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackXDebug.jpg)


## How To
* [[Une procédure détaillée de l'installation de VirtualBox sur le système hôte|HowTo VirtualBox]]    
* [[Une procédure détaillée de l'installation du stack LAMP|HowTo LAMP]]    
* [[Une procédure détaillée pour la création de virtual hosts dans apache|HowTo VHosts]]
* [[Une procédure détaillée de l'installation d'un environnement de développement avec xdebug|HowTo xdebug]]