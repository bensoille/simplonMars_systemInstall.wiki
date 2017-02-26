# Le langage côté serveur _PHP_
On a besoin d'un langage de programmation côté serveur, on a choisi d'essayer _PHP_. La documentation est surabondante sur le sujet, à commencer par le site officiel de l'éditeur : [http://php.net/](http://php.net/)    
**Notez que ces modules sont installés automatiquement par la méthode automatique (grâce à _apt_)**    


## Le module apache mod_php
Nous allons utiliser _PHP_ via le module _apache_ idoine (si, si, idoine), et profiter de sa simplicité d'installation malgré ses pauvres performances générales. Pour en savoir plus, c'est ici : [http://php.net/manual/fr/security.apache.php](http://php.net/manual/fr/security.apache.php)

## La lib phpmysql
On utilise aussi un _binding_ php <-> mysql , la documentation en ligne est abondante, notamment ici : [http://php.net/manual/en/mysqlinfo.library.choosing.php](http://php.net/manual/en/mysqlinfo.library.choosing.php) ou là : [https://dev.mysql.com/doc/apis-php/en/](https://dev.mysql.com/doc/apis-php/en/)    

## Les variables superglobales
Certaines informations d'environnement sont accessibles facilement via des variables superglobales dans PHP. La documentation est abondante, notamment [http://www.w3schools.com/php/php_superglobals.asp](http://www.w3schools.com/php/php_superglobals.asp)    
On utilise très courrament les superglobales **$_SERVER** , **$_POST** , **$_GET**    

## Le debugger _xdebug_
On doit pouvoir éxécuter les scripts _php_ en pas à pas, et ainsi pouvoir inspecter l'état de la mémoire, le stack, placer des breakpoints, ... Cette technique permet de produire un code d'une grande qualité.    
La documentation est abondante en ligne, à commencer par [le site de l'éditeur du paquet](https://xdebug.org/docs/remote), ou bien [une version plus digeste sur openclassrooms](https://openclassrooms.com/courses/php-utiliser-un-debogueur-pour-php-xdebug).    