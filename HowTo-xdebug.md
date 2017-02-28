# L'installation de l'environnement de développement complet

> **Disclaimer** : :exclamation: Cette configuration **ne doit pas** être exposée sur internet :exclamation:    
> Elle pose des problèmes de sécurité évidents. On installe ici cette architecture **dans une VM qui n'est accessible QUE depuis le système hôte**    

On va installer tout le nécessaire pour créer un projet PHP qui sera hébergé plus tard sur le nom de domaine [http://www.example.com](http://www.example.com). Prenons ce nom de domaine "éducatif" pour illustrer notre HowTo : 
* c'est un domaine réservé à des démonstrations, qui ne peut pas être acheté
* ce nom de domaine pointe vers un hébergement réel quelque part dans le monde
* lorsque les crawlers visiteront ce howto, ils ne tomberont pas sur un domaine qui appartient à quelqu'un au hasard ; on ne participera pas au pagerank d'inconnus...    

Sur notre machine locale, on va simuler le contrôle du domaine example.com , qui du point de vue de notre machine locale pointera vers notre VM. Pour tous les autres gens sur la planète, le domaine example.com pointera toujours vers l'hébergement réel du domaine.    

Il est évident qu'il faut avoir suivi les _HowTos_ dédiés pour construire la VM sur laquelle on va travailler : [[HowTo VirtualBox|HowTo-VirtualBox]] et [[HowTo LAMP|HowTo-LAMP]].    

## Installation du paquet _php5-xdebug_ dans la VM
Note : Les manipulations suivantes doivent être faites **dans la VM**

* On installe simplement le module _xdebug_ avec _apt_ :     
  ```bash
  sudo aptitude install php5-xdebug
  ```

Quelques liens pour en savoir plus sur _xdebug_ sont donnés dans [[ce paragraphe|PHP#le-debugger-xdebug]].    

On a besoin de configurer le module pour permettre du débug à distance ; en effet, les sources php **testées** se trouvent physiquement dans la VM. Le serveur web _apache_ de la VM va devoir communiquer avec notre éditeur de texte local pour permettre le pas à pas. Le principe est expliqué grossièrement dans [[ce paragraphe|Home#ajout-dun-debugger-php]].    

* Il faut ajouter des lignes au fichier **`/etc/php5/apache2/conf.d/20-xdebug.ini`** , pour qu'il ressemble à ça :     
  ```ini
  zend_extension=xdebug.so
  xdebug.remote_enable=1
  xdebug.remote_host=127.0.0.1
  xdebug.remote_connect_back=1    # Not safe for production servers
  xdebug.remote_port=9000
  xdebug.remote_handler=dbgp
  xdebug.remote_mode=req
  xdebug.remote_autostart=true    # Not safe for production servers
  xdebug.idekey=xdebug.atom
  ```

* Puis on redémarre _apache_ pour qu'il charge php avec notre module _xdebug_ configuré :     
  ```bash
  sudo service apache2 restart
  ```

On pourrait examiner un `phpinfo()` pour retrouver les détails de la configuration de notre module _xdebug_
![Capture phpinfo avec xdebug](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/phpinfo-xdebug.png)    

A ce stade on aboutit au stack logiciel suivant **dans la VM** : 
![Stack logiciel LAMP xdebug](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackLAMP-apachephpmysqlxdebug.jpg)

Le module _xdebug_ envoie ses messages durant l'éxécution des scripts _php_, mais aucun service n'écoute à l'adresse définie. Le service sera "branché" dans le paragraphe "[[tout brancher ensemble|HowTo-xdebug#tout-brancher-ensemble]], plus bas

## Installation des outils locaux
On a choisi l'éditeur de texte _Atom_, qui est configurable et open source. Il n'est pas disponible dans les dépôts d'ubuntu, il faut le charger depuis le site de l'éditeur : [https://atom.io/](https://atom.io/)    

**Sur la machine locale**, on va augmenter l'éditeur de texte, pour qu'il fournisse les fonctionnalités de base d'un IDE. Voir [la définition d'un IDE sur wikipedia](https://fr.wikipedia.org/wiki/Environnement_de_développement)    
Pour l'installation des plugins _Atom_, on va utiliser l'outil disponible dans _Atom_ lui-même, accessible via le menu 'Edit' -> 'Préférences' , puis l'onglet 'Install' à gauche de la fenêtre 'Settings' qui s'est ouverte. 

### Nouveau dossier de _projet_
* On va créer, **sur la machine locale**, le dossier qui accueillera nos sources _php_ qui seront versionnées par _git_ : 
  ```bash
  mkdir ~/project_example.com
  ```
  NOTE : mon home est ici _`/home/ben`_, le dossier sera créé à l'adresse _`/home/ben/project_example.com`_    

* Et on va "donner" ce dossier à _Atom_, en tant que _dossier de projet_ ; dans _Atom_ menu 'file' -> 'add project folder', puis choisissez le dossier `project_example.com` créé ci-dessus dans votre _home_

### Plugin atom _remote-sync_
Ce plugin va se charger de la synchronisation des sources _php_ entre notre copie locale (versionnée par _git_), et la copie "testée" qui est servie par le _apache_ de la VM. Le principe est brièvement expliqué [[dans ce paragraphe|Home#ajout-dun-procédé-de-duplication-des-sources]]    

On l'installe via l'outil interne d'_Atom_, comme dans la capture ci-dessous : 
![Installation plugin remote-sync dans Atom](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/installPluginAtomRemoteSync.png)

#### Configuration
La configuration du module se fait par projet, le détail sera donné dans le paragraphe "[[tout brancher ensemble|HowTo-xdebug#tout-brancher-ensemble]]" plus bas.    

### Plugin atom _php-debug_
Ce plugin fournit l'interface _serveur_ du procéde de _remote debug_.     


On l'installe via l'outil interne d'_Atom_, comme dans la capture ci-dessous : 
![Installation plugin php-debug dans Atom](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/installPluginAtomPhpDebug.png)

#### Configuration
On configure ce plugin globalement, principalement en lui donnant : 
* le **_path map_** : on renseigne le plugin des chemins des sources php de part et d'autre. Autrement dit, on définit la correspondance entre : 
  * le chemin des sources php sur la machine locale ; la copie des sources qui sera éditée dans _Atom_ et qui sera versionnée avec _git_
  * le chemin des mêmes sources dans la VM ; la copie des sources qui sera éxécutée dans l'_apache_ de la VM
* **le port** et éventuellement l'adresse **du _serveur de debug_** ; le port 9000 est le port par défaut, on laisse comme ça. L'adresse est 127.0.0.1 (_localhost_) par défaut.    

Un exemple de configuration est représenté par la capture ci-dessous : 
![Réglage plugin atom php-debug](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/settingPluginAtomPhpDebug.png)    


On aboutit à ce stade à l'architecture logicielle suivante **du point de vue du système hôte** : 
![Archi soft système hôte step 1](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackXDebug-step1.jpg)

## Création du _VHOST_ dans le _apache_ de la VM
Pour créer le nouveau _VHOST_ dans le _apache_ de la VM, on peut se reporter au [[HowTo dédié|HowTo-VHosts]].    

Ici, le nom de domaine sur lequel on va monter notre _VHOST_ est **example.com**, et on va placer son _DocumentRoot_ sur `/var/www/example.com`.    
On aboutit au fichier **`/etc/apache2/sites-available/example.com.conf`** suivant : 
```apache
<VirtualHost *:80>
        ServerName example.com
        ServerAlias www.example.com

        DocumentRoot /var/www/example.com

        ErrorLog ${APACHE_LOG_DIR}/example.com.error.log
        CustomLog ${APACHE_LOG_DIR}/example.com.access.log combined
</VirtualHost>
```
Ce fichier étant fourni, **procédez à toutes les étapes décrites dans le [[HowTo dédié|HowTo-VHosts]]**    
On a bien sûr activé le site avec un `sudo a2ensite example.com.conf` et rechargé apache par un `sudo service apache2 restart`, conformément au [[HowTo dédié|HowTo-VHosts]].

A ce stade, on aboutit au stack suivant, **dans la VM** : 
![Définition vhosts avec xdebug](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackXDebugVhosts.jpg)    

Et **du point de vue de la machine locale**, on a le stack suivant : 
![Stack avant de tout brancher ensemble](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackVBoxXDebug-step2.jpg)


## Tout brancher ensemble
Dans le dernier schéma, on constate qu'on a tout ce dont on a besoin, il reste juste à relier tout ceci ensemble : 
* configurer et tester le plugin _remote-sync_ pour s'assurer que ce dernier fonctionne
* "brancher" le module _xdebug_ de la VM sur notre plugin _Atom php-debug_ ; au moyen d'un tunnel ssh reverse
* configurer le plugin _php-debug_ pour lui fournir un _path map_ correct

### Configuration et test de la duplication de sources
On a créé précédemment dans _Atom_ un nouveau _dossier de projet_, qui se trouve physiquement sur notre machine locale. On avait créé le **dossier local `~/project_example.com`** .    

D'autre part, on a défini un nouveau _vhost_ dans le _apache_ de la VM, dont le _DocumentRoot_ a été placé **sur la VM à `/var/www/example.com`**. Et le dossier créé avec les bons droits dans la VM, évidemment...    

Il s'agit maintenant de régler le plugin _atom_ _remote-sync_ pour qu'il envoie une copie du fichier à chaque modification locale, automatiquement au bon endroit. Ce réglage est fait une fois pour toutes, via un clic droit sur le _dossier de projet_ dans la liste à gauche de la fenêtre d' _atom_ : 

![remote sync setting menu access](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/settingRemoteSyncMenu.png)

On configure **le dossier** avec les informations qu'on a utilisées tout au long de ces _HowTos_ : 
* on envoie les fichiers dans la VM via **scp**
* le hostname est **example.com**, la machine locale pense que ce nom de domaine pointe vers l'IP de notre VM grâce à la ligne ajoutée dans le fichier local `/etc/hosts`
* le **port 22** est utilisé par défaut pour scp et ssh
* le **target directory** est **`/var/www/example.com`**, il s'agit du _DocumentRoot_ du _vhost_ qu'on a créé dans le _apache_ de la VM
* le **username** est **simplon**, c'est l'utilisateur ssh qui a les droits d'écriture sur les fichiers côté VM
* on utilise un **password**, qui est **simplon** comme pour l'user ssh habituel. En fait on utilise précisément cet utilisateur ssh, puisque scp est un outil fourni par ssh. On pourrait utiliser une clé au lieu d'un mot de passe
* on **coche la checkbox uploadOnSave**, ce qui permettra au plugin de réagir à chaque écriture sur un fichier

![Remote sync plugin configuration details](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/settingRemoteSyncDetails.png)

On sauve et on teste que cette configuration fonctionne en créant un nouveau fichier `index.php` à la racine de notre dossier de sources locales :     
![atom folder new file access menu](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/newFileAccessMenu.png)

Ce fichier _php_ contiendrait le code suivant, pour tester : 
```php
<?php

$collector = '' ;

foreach($_SERVER as $key=>$value) {
  $collector .= $key . ' -> ' . $value . "<br />\n" ;
}

echo $collector ;

```

Lorsqu'on sauve le fichier, on voit un encart en bas de la fenêtre qui résume l'action de la synchro des sources : 
![Remote sync atom plugin action result on save](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/atomPluginRemoteSyncResult.png)

On est assurés de **conserver des fichiers identiques de part et d'autre** : les fichiers édités dans _atom_ seront strictement identiques côté local et dans la VM.    

### Tunnel _ssh_ reverse
**Le module _xdebug_ de la VM envoie déjà des messages de debug**, vers l'adresse locale 127.0.0.1, port 9000. Or aucun service n'est à l'écoute dans la VM à cette adresse et sur ce port.    
**On doit "brancher" cette sortie du module _xdebug_ de la VM à notre plugin _atom php-debug_ en local**.    
Ce plugin _Atom php-debug_, lui, écoute déjà lui aussi à l'adresse 127.0.0.1 de la machine locale, sur le port 9000.    
On va monter un tunnel ssh reverse, initié depuis la machine locale, et qui permettra une communication **depuis le module _xdebug_ de la VM vers notre plugin _atom php-debug_**. C'est cette direction "sortante" du point de vue de la VM qui exige de monter un tunnel **reverse**.    

On monte le tunnel dans un shell de la **machine locale** : 
```bash
ssh -N -f -R 9000:127.0.0.1:9000 simplon@example.com
```
> NOTE : dans le cas où le retour de cette commande ressemble à ` Warning: remote port forwarding failed for listen port 9000`, ça signifie qu'un tunnel similaire est déjà monté et occupe déjà le port 9000. Dans ce cas, on peut récupérer le(s) tunnel(s) en question avec un : 
> ```bash
> ps aux|grep 9000
> ben       6212  0.0  0.0  44920   708 ?        Ss   14:07   0:00 ssh -N -f -R 9000:127.0.0.1:9000 simplon@example.com
> ben       6302  0.0  0.0  44920   708 ?        Ss   14:16   0:00 ssh -N -f -R 9000:127.0.0.1:9000 simplon@example.com
> ben       6322  0.0  0.0  14264   980 pts/1    S+   14:18   0:00 grep --color=auto 9000
> ```

> Qu'on tue avec : 
> ```bash
> kill 6212 6302
> ```
> Puis on remonte un tunnel tout neuf avec la commande `ssh -R` ci-dessus.    

On aboutit à ce stade à l'architecture suivante, **du point de vue de la machine hôte** : 
![Complete stack xdebug with ssh reverse tunnel](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/schemaStackVBoxXDebugVHostsSshTunnel.jpg)

### Configuration du _path map_ du plugin atom _php-debug_
La configuration du plugin _php-debug_ de _atom_ est globale, on doit la modifier pour refléter l'architecture actuelle. On doit renseigner la correspondance entre : 
* le chemin des sources **dans la VM** ; ici le _DocumentRoot_ est sur **`/var/www/example/com`**
* le chemin des sources versionnées par _git_ **sur le système hôte** ; on a créé un _dossier de projet_ à **`~/project_example.com`**

Un exemple de réglage dans les settings du module (voir [[le paragraphe sur l'installation du plugin|HowTo-xdebug#configuration-1]]) : 
![example.com php-debug plugin setting](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/settingXdebugeExample.com.png)

## Y'a plus qu'à
Tout est prêt, nous pouvons commencer à :beetle: travailler en pas à pas et à travailler sans :bug: bugs...    

Il suffit maintenant de : 
* allumer le debugger dans _atom_
* placer un breakpoint 
* pointer le browser de la machine locale vers notre site [http://www.example.com](http://www.example.com)
* contrôler l'éxécution du script, directement dans _atom_

### Allumer le debugger dans _atom_
On clique le bouton en bas à gauche de la fenêtre d'_atom_ pour ouvrir l'encart des outils de debug : 
![Access debugger tools php-debug in atom](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/accessDebuggerToolsAtom.png)
On note la mention `Listening on port 9000...`

### Placer un breakpoint
On place un breakpoint sur une des premières lignes de notre script, pour que l'éxécution du script "fasse une pause" à cet endroit, en attendant qu'on agisse avec les outils de contrôle : 
![creation nouveau breakpoint php-debug atom](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/newBreakpointAtom.png)
On clique à l'endroit où se trouve le point bleu, et ça "allume" en vert le n° de ligne pour représenter le breakpoint.

### On pointe le browser vers le site web
On utilise son browser préféré **sur la machine locale** pour accéder au site web qu'on a monté sur _example.com_.    
On pointe donc son browser vers [http://www.example.com](http://www.example.com)    
La page ne répond pas, et c'est normal : **le script est en pause à l'endroit du breakpoint** et attend une instruction (continuer, step in, step out, stop, ...).

### On est enfin en pas à pas !!!
On voit dans _atom_ que le script est en pause à la ligne de notre breakpoint ; elle a un fond vert foncé : 
![Atom plugin php debug control during execution](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/atomPhpDebugControl.png)
On peut inspecter les variables dans le cadre _Context_, par exemple les _SuperGlobals_.    

On peut éxécuter pas à pas le script en cliquant le bouton _Step over_ par exemple, et voir la varialbe $collector se remplir à chaque itération de la boucle : 
![Atom plugin php debug control 2](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/atomPhpDebugControl2.png)

Le bouton _Step over_ éxécute la ligne en cours et pause à la suivante, alors que le bouton _Continue_ "déroule" le script jusqu'au prochain breakpoint rencontré.

## :palm_tree: Enjoy !! :palm_tree:
![Schéma stack total](https://github.com/bensoille/simplonMars_systemInstall/blob/master/images/schemaStackXDebug.jpg)

Vous maîtrisez maintenant un environnement professionnel de développement qui présente une foule d'avantages : 
* vous travaillez directement sur le nom de domaine final, ça vous fera gagner du temps lors de déploiements de _wordpress_, par exemple...
* vous ne gérez à la main QUE la copie des sources sur votre machine locale. C'est cette copie qui est versionnée avec _git_, si la VM flambe c'est pas grave.
* vous développez les nouvelles fonctionnalités hors internet. La VM n'est accessible QUE depuis votre machine locale
* vous développez vos scripts en les testant dans un debugger : vous avez la maîtrise fine des ressources de vos scripts
* on peut imaginer utiliser _vagrant_ ([https://www.vagrantup.com/](https://www.vagrantup.com/)) pour déployer très facilement des environnements similaires
* la liste est longue...
* ...
