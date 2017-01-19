# L'installation de _virtualbox_ sur le système hôte

## Installation de l'hyperviseur
L'installation se fait automatiquement via _apt_ : 
```bash
sudo apt-get install virtualbox
```

A l'issue de l'installation, vous devriez pouvoir démarrer l'hyperviseur : 
* soit par le lanceur/icone qui peut se trouver dans vos applications
* soit en console, avec un `virtualbox &`    

NOTE : vous pourriez avoir des problèmes à cause de l'_UEFI_ (cannot find kernel module)  ([voir ici](https://forums.virtualbox.org/viewtopic.php?f=7&t=77363&start=15)) ou bien parce que le _VT-x_ n'est pas activé dans votre _BIOS_ ([voir ici](http://druss.co/2015/06/fix-vt-x-is-not-available-verr_vmx_no_vmx-in-virtualbox/))

## La Machine Virtuelle
La _VM_ est fournie, il s'agit d'un [[Debian 8|OS Debian]] préinstallé dans un fichier _.vdi_, qui est le format de conteneur par défaut d'une _VM_ virtualbox.    
Il faut l'ajouter à l'hyperviseur, via le menu "machine" -> "ajouter". Vous lui donnez le fichier _.vbox_ qui se trouve à côté du gros fichier _.vdi_ (ce fichier _.vbox_ contient les réglages de la _VM_, pas ses données)    

