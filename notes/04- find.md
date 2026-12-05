avec -type

# Fichiers normaux
find /etc -type f

# Dossiers
find /var -type d

# Liens symboliques
find / -type l 2>/dev/null

# Fichiers de périphérique bloc (disques)
find /dev -type b

# Fichiers de périphérique caractère (terminaux)
find /dev -type c

# Sockets
find /run -type s

# Tubes nommés (pipes)
find / -type p 2>/dev/null

# Fichiers OU dossiers (type multiple)
find /common -type f,d



avec -name

# Par nom
find / -name "file1"
find / -name "*.conf"
find / -iname "*.CONF"          # insensible à la casse



avec -size 

# Par taille
find / -size +10M               # plus de 10 Mo
find / -size -1M                # moins de 1 Mo
find / -size 5k                 # exactement 5 Ko
find / -size +100M -size -500M  # entre 100 et 500 Mo




# Sans propriétaire / sans groupe
find / -nouser
find / -nogroup


# Fichiers ou dossiers vides
find / -empty
find / -type f -empty

# Par groupe / UID / GID
find / -group sysadms
find / -uid 5003
find / -gid 5003



avec -user

# Fichiers appartenant à l'utilisateur julien
find / -user julien 2>/dev/null

# Seulement les fichiers (pas les dossiers)
find / -type f -user julien 2>/dev/null




avec -perm

# Fichiers avec permissions exactes 644
find /common -type f -perm 644

# Fichiers qui ont AU MOINS ces permissions (le "-" devant)
find / -type f -perm -664

# Fichiers qui ont AU MOINS UN de ces bits (le "/" devant)
find / -type f -perm /022

# Fichiers avec SUID
find / -type f -perm -4000

# Fichiers avec SGID
find / -type f -perm -2000

# Dossiers avec SGID
find / -type d -perm -2000

# Fichiers avec SUID ou SGID
find / -type f -perm /6000 2>/dev/null

# Fichiers accessibles en écriture par "others"
find / -type f -perm -o+w 2>/dev/null



pour faire copie :
-exec	cp	-a	{}	/to/this/dir/	\;	2>/dev/null
