# Le serveur de bases de données _MySQL_
On a besoin de stocker et d'organiser des données, et éventuellement de mettre en relation ces données. Le serveur de bases de données va permettre de stocker ces données, et de les organiser par bases de données, tables, etc... _MySQL_ est un moteur de bases de données **relationnel**, je vous laisse vous docmenter sur le sujet (relationnel vs. nosql / clé valeur).    

Il existe énormément de documentation en ligne sur le sujet, à commencer par [http://dev.mysql.com/doc/refman/5.5/en/introduction.html](http://dev.mysql.com/doc/refman/5.5/en/introduction.html)    

## Clients
On y accède nativement avec un client mysql, qui est fourni lors de l'installation du serveur. Voyez [ici pour plus de détails](http://dev.mysql.com/doc/refman/5.5/en/tutorial.html)    

On va installer _phpmyadmin_ dans notre _stack LAMP_, qui est un autre client mysql. Celui-là utilise _PHP_ et ses bindings (libphpmysql) pour fournir une interface de gestion complète    

On peut citer d'autres clients mysql, comme notamment [MySQL WorkBench](https://dev.mysql.com/downloads/workbench/) (édité par Oracle), [sequelPro](http://www.sequelpro.com/) (macos), [Valentina Studio](http://valentina-db.com/en/valentina-studio-overview), et bien d'autres. Voir par exemple [cette liste](https://www.quora.com/What-is-the-best-MySQL-client-for-Mac-OS-X-or-Windows)