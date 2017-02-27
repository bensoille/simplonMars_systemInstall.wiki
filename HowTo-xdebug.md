# L'installation de l'environnement de développement complet

## Installation du paquet _php5-xdebug_ dans la VM
On installe simplement le module _xdebug_ avec _apt_ : 
```
sudo aptitude install php5-xdebug
```

On a besoin de configurer le module pour permettre du débug à distance ; en effet, les sources php **testées** se trouvent physiquement dans la VM. Le serveur web _apache_ de la VM va devoir communiquer avec notre éditeur de texte local pour permettre le pas à pas.
Il faut ajouter des lignes au fichier _/etc/php5/apache2/conf.d/20-xdebug.ini_ , pour qu'il ressemble à ça : 
```apache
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
Puis on redémarre _apache_ pour qu'il charge php avec notre module _xdebug_ configuré : 
```bash
sudo service apache2 restart
```

## Installation des outils locaux

### Plugin atom _remote-sync_
#### Configuration

### Plugin atom _php-debug_
#### Configuration

## Création du _VHOST_ dans le _apache_ de la VM

## Tout brancher ensemble

## Enjoy :)