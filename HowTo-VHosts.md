# Les virtual hosts dans apache
Le principe général des _virtual hosts_ dans apache est expliqué [dans ce paragraphe](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/wiki/Serveur-Web-apache2#les-vhosts).   

On va s'attacher dans ce HowTo à créer 2 nouveaux virtual hosts dans apache, accessibles aux URLs : 
* [http://simplonsandbox1.local](http://simplonsandbox1.local)
* [http://simplonsandbox2.local](http://simplonsandbox2.local)    
   
**Toutes les commandes ci-dessous sont à éxécuter dans la VM, connecté via ssh** , sauf avis contraire.    

## La résolution de nom : le _DNS_, le fichier `/etc/hosts`
On va déclarer **localement** les noms de domaine dont on a besoin. En effet, la résolution de nom de domaine se fait en plusieurs étapes, lorsque vous demandez _google.com_, par exemple.    
L'idée est de trouver une correspondance _nom de domaine_ <-> _adresse IP du serveur qui l'héberge_. La résolution du nom se fait dans cet ordre, en très gros : 

1. recherche du nom de domaine localement dans le fichier local `/etc/hosts`    
2. si pas trouvé, interrogation du serveur DNS dont l'adresse est configurée dans le fichier local `/etc/resolv.conf`    
Plus d'informations ici : [https://debian-handbook.info/browse/stable/sect.hostname-name-service.html](https://debian-handbook.info/browse/stable/sect.hostname-name-service.html)    

On va déclarer nos noms de domaine dans le fichier `/etc/hosts` donc, pour bypasser la résolution "officielle" du nom de domaine. Notre système local saura où pointer pour accéder au service derrière simplon1.local , mais il sera le seul.    

* **on édite le fichier `/etc/hosts`** pour y ajouter nos 2 noms de domaine locaux ; `sudo pico /etc/hosts` fait le job. On ajoute les 2 lignes suivantes au fichier : 
```
192.168.56.101 simplonsandbox1.local
192.168.56.101 simplonsandbox2.local
```
* **on vérifie que le nom est bien résolu**, par exemple en lançant un `ping` : 
```
$ ping simplonsandbox1.local
PING simplonsandbox1.local (192.168.56.101) 56(84) bytes of data.
```
Les 2 noms de domaine pointent sur la même adresse IP : c'est apache qui va router la requête vers le bon vhost en examinant la valeur du _header_ _Host_. Voir [ce paragraphe](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/wiki/Serveur-Web-apache2#a-chaque-requ%C3%AAte-entrante).

## Désactiver le site `000-default`
Le vhost `000-default` activé par défaut lors de l'installation via _apt_ doit être désactivé. En effet, il est configuré SANS valeur de `ServerName`, et joue donc le rôle de _catchall_    
On le désactive simplement avec un 
```bash
sudo a2dissite 000-default
```

## Création des vhosts
On va créer les 2 fichiers de configuration de nos virtual hosts : 
```bash
sudo pico /etc/apache2/sites-available/simplonsandbox1.local.conf
```
Ce fichier doit contenir a minima : 
```apache
<VirtualHost *:80>
    DocumentRoot /var/www/simplon1
    ServerName simplonsandbox1.local
</VirtualHost>
```
Idem pour le nom de domaine **simplonsandbox2.local**

## Création des dossiers configurés comme _DocumentRoot_
On crée les dossiers qui vont accueillir les sources des sites hébergés dans les vhosts. Ce sont les chemins définis comme _DocumentRoot_ dans les configurations des vhosts.    
* **on crée les dossiers**
```bash
sudo mkdir /var/www/simplon1
sudo mkdir /var/www/simplon2
```
* **puis on les attribue à l'user unix `www-data`**
```bash
sudo chown -R www-data.www-data /var/www/simplon1
sudo chown -R www-data.www-data /var/www/simplon1
```
* **puis on ouvre les droits en 775**
```bash
sudo chmod -R 775 /var/www/simplon1
sudo chmod -R 775 /var/www/simplon1
```
* **puis on ajoute l'user `simplon` au groue `www-data`**
De cette manière l'user simplon pourra se servir des fichiers comme il veut
```bash
sudo adduser simplon www-data
```

## Activation des vhosts
On active les sites configurés comme vhosts ;
```bash
a2ensite simplonsandbox1.local
a2ensite simplonsandbox2.local
```

## Redémarrage apache
On redémarre apache, les sites devraient être accessibles après ça : 
```bash
sudo service apache2 restart
```

A ce stade, on a le stack complet LAMP avec vitual hosts : 
![stack complet](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackLAMP.jpg)

## Les sites sont accessibles
On place un fichier `/var/www/simplon1/index.php` qui contient : 
```php
<?php
phpinfo() ;
?>
```
Et un autre fichier `/var/www/simplon2/index.php` qui contient : 
```php
<?php
echo 'sur le vhost simplon2' ;
?>
```
    
## On accède aux sites
**Depuis le système hôte** on dirige son navigateur web sur les URLs :     
* [http://simplonsandbox1.local](http://simplonsandbox1.local)    
* [http://simplonsandbox2.local](http://simplonsandbox2.local)
* [http://simplonsandbox1.local/phpmyadmin](http://simplonsandbox1.local/phpmyadmin)    
* [http://simplonsandbox2.local/phpmyadmin](http://simplonsandbox2.local/phpmyadmin)     

## La réécriture d'URL
Voir le [[How To dédié|HowTo URLrewriting]].    

