# Donner des droits à un utilisateur
setfacl -m u:julien:rw /dossier/fichier

# Donner des droits à un groupe
setfacl -m g:sysadms:rx /dossier


# Récursif
setfacl -R -m u:julien:rwx /dossier


# Supprimer l'ACL d'un utilisateur
setfacl -x u:julien /dossier/fichier

# Supprimer toutes les ACL
setfacl -b /dossier/fichier


# Interdire tout accès à un utilisateur
setfacl -m u:anna:--- /dossier/fichier







example d'un white test pour un fichier dans un dossier 









verification
# Voir les ACL
getfacl /dossier/fichier