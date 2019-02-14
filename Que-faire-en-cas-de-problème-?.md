Voici la liste des problèmes connus et de leur solution, quand elle est connue.
> Cette page présupose que vous avez déjà vérifier que tous les branchements soient correct, si ce n'est pas le cas considérez ceci comme la première étape à faire pour le moindre problème.

# Micro
## Le micro est bloqué, peu importe le niveau sonore
Le micro utilisé semble avoir tendance à accumuler l'électricité statique, en particulier après plusieurs jours de travail.  
> Débranchez le quelques instant, pour qu'il se vide du statique en question, puis rebranchez le, recommencez tant que le problème persiste

# Caméra
## Le programme plante au moment de changer de diapositive et m'indique qu'il ne reçoit aucune réponse de la part de la caméra
Cela arrive parfois, si la mise en place de la machine est trop rapide, l'allocation mémoire pour la vidéo n'as pas le temps d'avoir lieu.  
ouvrez un terminal et tapez  
> cd dev/hurlomaton  
> bash lancement.sh  

si le problème persiste, redémarrez la machine et attendez un petit peu avant de valider la connection du micro

# Boutons
## lorsque j'appuis sur le bouton noir pendant la séquence de démarrage, le hurlomaton m'affiche "pressed white" 
Cette erreur peut provenir du fait que le bouton noir n'est pas/est mal branché.  
> Assurez-vous que tous les fils soient encore en place.  
> Referrez-vous au schéma de branchement (à venir) pour vérifier que les boutons soient au bon emplacement

## lorsque j'appuis sur le bouton blanc lors de la séquence de démarrage, le hurlomaton m'affiche "pressed black"
Cette ereur arrive lorsque les boutons sont décallés d'un cran.  
> débranchez les boutons et rebranchez-les un cran en dessous.

# Imprimante
## l'imprimante prends la feuille puis la ressort vierge en m'indiquant "format de papier incorrect"
Cette erreur vient du fait que les capteurs papiers des imprimantes de la gamme Selphy sont très sensibles
> éteignez l'imprimante et nettoyez l'intérieur.

# Mon erreur n'apparait pas sur cette page/n'est pas connue
> Contactez la dernière personne à avoir travailler sur la machine et décrivez l'état de la machine ainsi que l'erreur avec le plus de détails possible, envoyez lui des photos en plus si possible.