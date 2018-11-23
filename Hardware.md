# liste du matériel utilisé pour la réalisation de ce projet
Sont présentés ici la liste des composants utilisé dans le Hurlomaton de la FABrique du Loch, ainsi que les détails associés.
* [Raspberry](https://github.com/fabloch/hurlomaton/wiki/_new#raspberry-pi)
* [Arduino](https://github.com/fabloch/hurlomaton/wiki/_new#arduino-micro)
* [Caméra](https://github.com/fabloch/hurlomaton/wiki/_new#cam%C3%A9ra-v2-pour-raspberry-pi)
* [Micro](https://github.com/fabloch/hurlomaton/wiki/_new#micro-adafruit)
* [Spots](https://github.com/fabloch/hurlomaton/wiki/_new#spots-lumineux)
* [Boutons](https://github.com/fabloch/hurlomaton/wiki/_new#bouton-blanc-oui)
* [Imprimante](https://github.com/fabloch/hurlomaton/wiki/_new#imprimante-selphy-cp_1200)

***
## Raspberry Pi
### informations générales
* modèle: 3B
* Raspbian (_version à vérifier_)
### utilité
Le Raspberry est le "cerveau" de la machine

***

## Arduino micro
### utilité
Sert à la gestion des Entrées/sorties pour:
* les spots
* le micro
* le vumètre

***
## Caméra V2 pour Raspberry Pi
### informations générales
* Connection: port dédié sur Raspberry (entre aux. et HDMI)
* résolution: 8MP
* emplacement machine: entre l'écran et le micro

### utilité
La caméra fournis un feed constant au Raspberry, dont un snapshot est fait au moment de prendre la photo.

### Script(s) l'exploitant
* 3_hurlomaton.py

***
## Micro Adafruit
### informations générales
* Connection: GPIO 2/pin #3
* Gain ajustable
* emplacement machine: sur le dessus, dans la mousse

### utilité
lorsqu'il capte un son assez puissant pendant 3 seconde, le Raspberry fait le snapshot de la caméra

### Script(s) l'exploitant
* 3_hurlomaton.py

***
## Spots lumineux
### informations générales
* Connection: GPIO 4/pin #5
* emplacement machine: autour de l'écran

### utilité
Sert de "flash" au moment de prendre la photo

### Script(s) l'exploitant
* 3_hurlomaton.py

***
## bouton blanc "oui"
### informations générales
* Connection: GPIO 18/pin #12 (GND en pin #14)
* emplacement machine: dans un boitier externe

### utilité
Sert à confirmer une demande d'impression

### Script(s) l'exploitant
* 1_crop_watch.py
* 3_hurlomaton.py

***
## bouton noir "non"
### informations générales
* Connection: GPIO 23/pin #16 (GND en pin#14)
* emplacement machine: dans un boitier externe

### utilité
Sert à infirmer une demande d'impression

### Script(s) l'exploitant
* 1_crop_watch.py
* 3_hurlomaton.py

***
## Imprimante Selphy CP_1200
### informations générales
* Connection: USB
* Contrôlée par CUPS
* emplacement machine: extérieur

### utilité
Permet d'imprimer les photos ayant été prises

### Script(s) l'exploitant
* 4_print_watch.py