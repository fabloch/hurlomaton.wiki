Voici les résumés des principaux scripts du Hurlomaton
* [hardware_check](https://github.com/fabloch/hurlomaton/wiki/Logiciel#0_hardware_checkpy)
* [crop_watch](https://github.com/fabloch/hurlomaton/wiki/Logiciel/_edit#1_crop_watchpy)
* [upload_watch](https://github.com/fabloch/hurlomaton/wiki/Logiciel/_edit#2_upload_watchpy)
* [hurlomaton](https://github.com/fabloch/hurlomaton/wiki/Logiciel/_edit#3_hurlomatonpy)
* [print_watch](https://github.com/fabloch/hurlomaton/wiki/Logiciel/_edit#4_print_watchpy)

# 0_hardware_check.py
## Que fait-il ?
Hardware_check test les éléments matériel principaux du Hurlomaton dans cet ordre:
* **Électricité Statique**: si jamais la machine à accumuler de l'électricité statique, le micro sera constament en position haute
* **Micro**: on vous demandera de hurler afin de s'assurer que le micro soit bien connecté
* **Caméra**: hardware_check va démarrer la caméra et validera automatiquement si il la trouve
* **Boutons**: On vous demandera d'appuyer sur chacun un part un histoire de s'assurer qu'ils soient correctement branché.
* **Internet**: On vous demandera de confirmer (bouton blanc) ou infirmer (bouton noir) l'utilisation d'internet, si vous confirmez, le programme testera la connection internet, sinon il passera juste à l'étape suivante
* **Imprimante**: Même deal que pour internet, cependant vous devrez vérifiez vous même l'impression  

Suite à cela, il lancera les autres scripts. Hurlomaton et Crop_watch sont toujours lancés, Upload_watch et Print_watch ne sont lancé que si vous avez demander à utiliser l'imprimante et/ou internet

## Qu'exploite t'il ?
absolument tout ce qu'on trouve dans le projet.

# 1_crop_watch.py
## Que fait-il ?
Crop_watch inspecte le contenu du dossier to_crop, quand une nouvelle photo arrive, il la crop, l'enregistre dans to_upload et si l'utilisateur veut qu'elle soit imprimée, la dépose sur un fichier "polaroïd" et l'envoit dans to_print.
## Qu'exploite-t-il ?
* Libraries:
  * sys
  * shutil
  * time
  * io
  * pyinotify
  * requests
  * PIL
  * RPi
  * datetime
* Entrées:
  * to_crop
  * bouton blanc "oui"
  * bouton noir "non"
* Sorties:
  * to_upload
  * to_print

# 2_upload_watch.py
## Que fait-il ?
Upload_watch inspecte le contenu du dossier to_upload, quand une nouvelle photo arrive, il la met en ligne sur le site hurlomaton.com
## Qu'exploite-t-il ?
* Librairies:
  * sys
  * shutil
  * time
  * io
  * pyinotify
  * requests
  * PIL
* Entrée:
  * to_upload
* Sorties:
  * hurlomaton.com

# 3_Hurlomaton.py
## Que fait-il ?
Hurlomaton est le script chargé de l'affichage de l'interface et de la prise des photos si le son est assez fort assez longtemps
## Qu'exploite-t-il ?
* Librairies:
  * datetime
  * time
  * shortuuid
  * RPi
  * PIL
  * os
* Entrée
  * le micro
  * la caméra
* Sortie
  * to_crop
  * l'écran

# 4_print_watch.py
## Que fait-il ?
Print_watch inspecte le dossier to_print, quand un nouveau polaroïd arrive, il demande à la Selphy de l'imprimer
## Qu'exploite-t-il ?
* Librairies:
  * subprocess
  * time
  * pyinotify
  * PIL
* Entrées:
  * to_print
* Sorties:
  * Imprimante (Canon Selphy CP_1200)