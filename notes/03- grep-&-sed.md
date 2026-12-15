# Recherche simple

grep "mot" fichier


# Insensible à la casse

grep -i "mot" fichier

# Inverser (lignes qui NE contiennent PAS le mot)

grep -v "mot" fichier

# Afficher seulement les noms des fichiers

grep -rl "mot" /etc

# Début et fin de ligne

grep "^root" /etc/passwd        # commence par root

grep "bash$" /etc/passwd        # finit par bash



# Cas classique de l'examen : copier les lignes contenant un mot dans un fichier

grep "mot" /qui/setrouve/dans/cedossier > /root/resultat.txt

grep "seismic" /usr/share/dict/words > /root/lines



change in the file nopass '!!' with 'nopass'

sed -i 's/!!/nopass/g' /home/tekup/nopass

sed -i 's|/|:|g' /home/tekup/sp
