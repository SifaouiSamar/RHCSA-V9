# version kernel

uname -r 


# Target :

contient all system targets :

systemctl list-units --type=target --all >> /home/tekup/start


# list packages start with s 

rpm -qa | grep '^s' > /home/sp


# Script.sh

1. Créer le fichier        vim /root/script.sh

2. Première ligne          #!/bin/bash

3. Écrire les commandes    (une par ligne, chemins absolus)

4. Rendre exécutable       chmod +x /root/script.sh

5. Exécuter                /root/script.sh   (ou ./script.sh depuis son dossier)
