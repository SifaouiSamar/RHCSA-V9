# Voir le umask actuel
umask


# Changer le umask (session courante)
umask 027

# Permanent pour un utilisateur
echo "umask 027" >> ~/.bashrc 
echo "umask 027" >> /dir/julien/.bashrc 


comment le calculer ?
il te demande rwxr-x--- ou directement 750 a un dossier 
r=4 ; w=2 ; x=1

on calcule :
777-750=027

umask=027