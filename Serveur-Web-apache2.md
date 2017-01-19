# Le service _web_
On a besoin de fournir du contenu _html_ aux visiteurs de nos sites, qui viendront se connecter à nos services avec leur navigateur web.    
Pour ça, on doit installer la brique logicielle qui va prendre en charge les requêtes / réponses. Plusieurs logiciels très différents permettent cette prise en charge. On peut citer, notamment :    
* [nginx](https://www.nginx.com/resources/wiki/)
* [lighttpd](https://www.lighttpd.net/)
* [Microchiotte IIS](https://www.iis.net/)
* [tomcat (java)](http://tomcat.apache.org/)
* ... la liste est TRES longue, ce ne sont ici que les plus répandus    

On a porté notre choix sur le serveur [apache2 httpd](https://httpd.apache.org/) , qui présente les avantages suivants : 
* très grande facilité d'installation
* on y ajoute facilement un module _mod_php_ , qui est chargé dans apache au démarrage, qui fournit un interpréteur PHP
