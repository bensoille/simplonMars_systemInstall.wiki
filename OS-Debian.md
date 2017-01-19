# Le système d'exploitation
La documentation en ligne est pléthorique, notamment sur le propre site de l'éditeur de l'OS : [https://www.debian.org/](https://www.debian.org/)    

L'image ISO d'installation peut être téléchargée ici, de préférence via _bitTorrent_ pour ne pas charger les serveurs de _Debian_ : [https://www.debian.org/CD/torrent-cd/](https://www.debian.org/CD/torrent-cd/)    
La version qui vous intéresse est la version "stable", vous prendrez la version qui correspond à votre matériel (aujourd'hui pour la plupart du matériel grand public c'est la _[amd64](http://cdimage.debian.org/debian-cd/current/amd64/bt-cd/)_ qui est utilisée).    
Notez que vous pourrez installer _Debian_ sur un grille-pain, et qu'il existe une distribution _Debian_ pour _Raspberry_ : [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)    

L'_OS_ fournit un certain nombre d'outils qu'on va utiliser pour notre installation :    

## _apt_ , la gestion des paquets
Les logiciels sont distribués via des dépôts centralisés, on ne va pas télécharger chaque brique logicielle sur le site de l'éditeur.    
_apt_ permet en outre de gérer les dépendances entre les paquets. Ainsi par exemple, lorsqu'on installe via `apt-get install` le paquet _Skype_, les librairies externes nécessaires (codecs audio, librairies réseau) sont aussi installées, automatiquement.    

La documentation est abondante à ce sujet, notamment sur le wiki de _Debian_ : [https://wiki.debian.org/Apt](https://wiki.debian.org/Apt) .    

En résumé, ce système permet de conserver une compatibilité totale entre les différents logiciels, puisque les _packages_ sont gérés par une communauté de développeurs obsédés par la **qualité**. _Debian_ préfère fournir des logiciels stables plutôt que de fournir au plus vite les nouvelles fonctionnalités (qui introduisent potentiellement des bugs).

## _sudo service_ , l'orchestration des services
Les services qu'on va installer tourneront en arrière-plan et en permanence. On dispose d'outils pour gérer leur état, les démarrer/arrêter, les reconfigurer, etc...    
La documentation sur l'implémentation de ces gestionnaires dans _Debian_ est abondante, vous pouvez lire [la page du wiki _Debian_ à ce sujet](https://wiki.debian.org/fr/Daemon)