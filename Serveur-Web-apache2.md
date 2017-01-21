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

On configure des vhosts dans des fichiers de configuration qui se trouvent dans `/etc/apache2/sites-available/`. Ce sont des fichiers texte, dans lesquels on inscrit les détails de chaque site/_virtual host_. Un exemple de fichier `/etc/apache2/sites-available/simplonsandbox1.local` : 
```apache
<VirtualHost *:80>
    ServerName simplonsandbox1.local
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/simplon1

    ErrorLog ${APACHE_LOG_DIR}/simplonsandbox1.local.error.log
    CustomLog ${APACHE_LOG_DIR}/simplonsandbox1.local.access.log combined
</VirtualHost>
```
Il s'agit ici de la configuration minimale d'un _virtual host_ dans apache, la documentation est abondante sur le sujet; vous pouvez commencer par la lecture de [quelques exemples ici](https://httpd.apache.org/docs/2.4/vhosts/examples.html) pour vous rendre compte des possibilités de configuration.    

Notez ici la valeur de `ServerName`. **C'est cette valeur qui va permettre à apache de router les requêtes entrantes vers le bon _vhost_**.    

Lors de son démarrage, apache lit chaque fichier de configuration des vhosts présents dans `/etc/apache2/sites-enable/` (les _vhosts_ qui ont été préalablement activés avec `sudo a2ensite vhostname`)    
Puis apache attend les requêtes _http_ entrantes, en écoutant sur le port 80 notamment (par défaut, modifiable dans `/etc/apache2/ports.conf`)    

### A chaque requête entrante
A chaque fois qu'un utilisateur accède au serveur web ([via son IP, après résolution DNS](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/wiki/HowTo-VHosts#la-r%C3%A9solution-de-nom--le-dns-le-fichier-etchosts)) avec son navigateur, le serveur apache "examine" les valeurs des headers _htttp_.    
Ci-dessous la capture d'écran du _developer tools_ de chrome, qui affiche le détail des _request headers_. Ce sont des valeurs qui sont envoyées à chaque requête qui part du navigateur du client, et qui permettent de transiter des informations d'état, notamment. La documentation est abondante sur le sujet, notamment [https://openclassrooms.com/courses/les-requetes-http](https://openclassrooms.com/courses/les-requetes-http)    

![Screenshot developer tools describing request headers](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/Screenshot_header_http.png)     

Le hader utile ici est le header **Host** . Cette valeur est examinée par apache avant toute chose, et : 
* si le domaine fait partie des `ServerName` configurés dans les _virtual hosts_, la requête est routée vers ce _virtual host_
* sinon, c'est le site _default_ qui joue éventuellement le rôle de _catchall_ (si ce _vhost default_ est activé)    

## La réécriture d'URL
Apache fournit un module (qui n'est pas forcément chargé par défaut) qui permet d' "inventer" des jolies URLs virtuelles. La doc (joufflue) est ici, pour les plus téméraires : [http://httpd.apache.org/docs/current/mod/mod_rewrite.html](http://httpd.apache.org/docs/current/mod/mod_rewrite.html)    
L'intérêt de cette technique est multiple, à tel point que cette technique est devenue un standard dans le monde du web.    
En effet, elle permet notamment :    
* un excellent référencement naturel, pour peu qu'on construise des URLs sémantiquement bien pensées    
* de proposer à l'utilisateur des adresses concises et faciles à retenir    
* de distribuer les requêtes éventuellement vers les contrôleurs les moins chargés, et ainsi initier une répartition de charge    
* ...    

La documentation est abondante : [d'un point de vue marketing](http://www.beeseen.com/blog/tips-and-advice/seo-tips-and-advice/seo-url-rewriting-dynamic-urls/comment-page-1), et [quelques conseils](https://moz.com/blog/15-seo-best-practices-for-structuring-urls), pour se mettre sur la voie.    

**Ce modue _rewrite_ doit être activé avant toute chose**, et apache doit être configuré pour autoriser les opérations de réécriture. Voir le [[HowTo dédié|HowTo URLrewriting]].    

### Le fichier _.htaccess_
La documentation est abondante sur le sujet, notamment sur le site web de _apache httpd_ : [http://httpd.apache.org/docs/current/howto/htaccess.html](http://httpd.apache.org/docs/current/howto/htaccess.html)
    
On peut reconfigurer spécifiquement le comportement d'apache, dossier par dossier. Il suffit de poser un fichier _.htaccess_ dans un dossier, pour que les accès web aux fichiers présents dans ce dossier soient modifiés.    

Parmi d'autres choses, on peut configurer dans un _.htacess_ la réécriture d'URL. Ceci utilise des techniques d'**expressions régulières**.    

### Les expressions régulières
Cette technique est extrêmement utilisée dans tous les langages de programmation, , et la documentation est TRES abondante : **[une bonne introduction sur openclassrooms](https://openclassrooms.com/courses/concevez-votre-site-web-avec-php-et-mysql/les-expressions-regulieres-partie-1-2)**, [une appli en ligne pour tester vos regexps](https://regex101.com/), [la liste est longue sur google...](https://www.google.fr/search?q=expressions+regulieres)    
On peut aussi jeter un oeil là : [le rewrite expliqué avec précision](https://httpd.apache.org/docs/trunk/fr/rewrite/intro.html#rewriterule)

### Les références arrière, back references
Un peu de documentation ici [https://httpd.apache.org/docs/trunk/fr/rewrite/intro.html#regex](https://httpd.apache.org/docs/trunk/fr/rewrite/intro.html#regex)