
# Quelques informations complémentaires :
Ceci permet d'utiliser un ESP8266 pour récupérer les information d'un compteur électrique

- Compatible uniquement avec les linky en mode historique (mode standard non supporté)
   le mode actuel de votre linky peut-être consulté directement sur celui-ci.
   Pour un linky, il Convient de changer la résistance d'entrée du TIC par une valeur plus faible (1.2k au lieu de 4.3k)
- Aide mémoire pour le montage :
Image pour vérifier la polarité de l'optocoupleur et du mosfet:
![](https://raw.githubusercontent.com/schmurtzm/LibTeleinfo/Autoconnect/doc/TeleinfoDetails.png)


Rappel du schema complet pour ESP :
![](https://raw.githubusercontent.com/schmurtzm/LibTeleinfo/Autoconnect/doc/Wifinfo-sch.png)

- Aide mémoire pour le diagnostique si aucune donnée n'est remontée :
Si votre montage ne fonctionne pas utiliser un oscilloscope en sortie de TIC, puis derrière l'optocoupleur et enfin derrière le Mosfet. Vous dezvez systématiquement avoir un signal de ce genre :

image

Dans le but de diagnostiquer votre montage, vous pouvez également utiliser un FTDI connecté via Termite avec le paramétrage suivant : 
