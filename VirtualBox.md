# La virtualisation
On installe notre _stack LAMP_ dans une _VM_, ce qui permet de : 
* installer tous les _packages_ dans un conteneur hermétique, sans impacter son poste de travail
* développer et tester son appli dans les conditions réelles (versions de packages, etc...)
* cloner à l'envi les VMs pour tester des choses
* démarrer de multiples instances et ainsi construire un _cluster_, ou un _cloud_
* modifier les _VMs_ pour ajuster la RAM, le CPU, ... alloués    

On a choisi _virtualbox_ pour sa facilité d'utilisation. La documentation est abondante, notamment sur le site de l'éditeur, et en français PDF : [http://download.virtualbox.org/virtualbox/UserManual_fr_FR.pdf](http://download.virtualbox.org/virtualbox/UserManual_fr_FR.pdf)    

Les images _virtualbox_ des machines virtuelles ont été fournies. Il s'agit d'un [[OS Debian 8|OS Debian]], préinstallé dans une _VM_. Il reste à y installer le _stack LAMP_

L'architecture cible du système hôte après l'installation de _virtualbox_ peut être représentée comme suit :    
![Stack with virtualbox](https://github.com/bensoille/simplonMars_systemInstall_W09-10-11/blob/master/images/schemaStackVBox.jpg)    

Chaque brique encadrée en rouge, qui repose sur _VirtualBox_, est un conteneur hermétique, une _VM_. Chaque _VM_ "fait tourner" son propre _OS_, comme si c'étaient des machines physiques.    

Ici, nous allons nous limiter à **une seule _VM_**, dans laquelle nous allons installer notre _stack LAMP_ qui pourra héberger de multiples _virtual hosts_ via _apache_

## La configuration réseau des _VMs_
Les _VMs_ auront besoin de : 
* interroger le vaste internet (connexion sortante)
* héberger des services, et les rendre accessibles depuis (a minima) la  machine hôte (connexion entrante)    

Et puis on a besoin de trouver une configuration / archi réseau qui marchera PARTOUT, même à l'école Centrale :) (on NE PEUT PAS faire de connexion par pont à l'école Centrale, les IPs sont rares)    
Plus d'infos sur le _virtual networking_ ici : [https://www.virtualbox.org/manual/ch06.html](https://www.virtualbox.org/manual/ch06.html)

### Connexion sortante
Pour ça, rien de plus facile : il suffit de laisser la carte réseau de la _VM_ se configurer en _NAT_.   
On donne donc à la VM une _interface 1_ en _NAT_ . Ca donnera à la VM la possibilité d'interroger le vaste internet.

### Connexion entrante
Ici, c'est un peu plus délicat, il faut demander à _virtualbox_ de créer un "host-only network". Je vous laisse découvrir cette technique [ici](https://www.virtualbox.org/manual/ch06.html#network_hostonly)    
Une fois fait via les réglage de l'hyperviseur _virtualbox_ (PAS les réglages de la _VM_), vous aurez créé un réseau virtuel qui s'appelle `vboxnet0`

Puis, on "donne" aux _VMs_, via les réglages de la _VM_ dans _virtualbox_, une 2ème interface réseau en _host only network_, sur `vboxnet0` dans la liste déroulante.    


On peut maintenant démarrer la _VM_, et s'y connecter avec `ssh simplon@192.168.56.101` depuis le système hôte.