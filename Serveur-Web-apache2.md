# Le service _web_
On a besoin de fournir du contenu _html_ aux visiteurs de nos sites, qui viendront se connecter à nos services avec leur navigateur web.    
Pour ça, on doit installer la brique logicielle qui va prendre en charge les requêtes / réponses. Plusieurs logiciels très différents permettent cette prise en charge. On peut citer, notamment :    
* [nginx](https://www.nginx.com/resources/wiki/)
* [lighttpd](https://www.lighttpd.net/)
* [Microchiotte IIS](https://www.iis.net/)
* [tomcat (java)](http://tomcat.apache.org/)
* ... la liste est TRES longue, ce ne sont ici que les plus répandus    

On a porté notre choix sur le serveur **[apache2 httpd](https://httpd.apache.org/)** , qui présente les avantages suivants : 
* très grande facilité d'installation
* on y ajoute facilement un module _mod_php_ , qui est chargé dans apache au démarrage, et qui fournit un interpréteur PHP    

La documentation est très abondante sur le sujet, je vous conseille la lecture de la procédure détaillée (manuelle, on ne fera pas comme ça, nous on va utiliser une méthode automatique). Vous pourrez connaitre en détails les tenants et aboutissants de la liaison _apache_ <-> _PHP_ <-> _MySQL_ . La page est ici : [http://php.net/manual/fr/install.unix.apache2.php](http://php.net/manual/fr/install.unix.apache2.php)    

Par la suite, la configuration de _PHP_ est très facile puisqu'il est "inclus" dans apache.    
Et puis on ajoute / supprime / active / désactive très facilement des _hôtes virtuels_.

## Les vhosts
Le serveur web DOIT permettre d'héberger plusieurs sites sur le même serveur physique. Ces différents sites (on appelle ça des _vhosts_ dans apache) seront accédés par des adresses / URL différentes.    
Un peu comme dans le monde réel, quoi :)    


