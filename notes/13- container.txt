# ==================== DOCKERFILE + IMAGE ==============================

# 1- Créer l'utilisateur (root)
useradd dbuser1
passwd dbuser1

# 2- Installer podman (root)
dnf install podman -y

# Clé SSH pour éviter de retaper le mot de passe (root)
ssh-keygen -t rsa
ssh-copy-id dbuser1@localhost

# 3- Connexion
ssh dbuser1@localhost

# 4- Dossier de travail (dbuser1)
mkdir pdf
cd pdf

# 5- Télécharger le Dockerfile et l'application (dbuser1)
wget link
wget link

# 6- Construire l'image (dbuser1)
podman build -t pdfconvert .

# Vérification (dbuser1)
podman images


# ========================= CRÉER LE CONTAINER =========================

# 1- Sortir du ssh
exit

# 2- Créer les volumes sur l'hôte (root)
mkdir -p /data/input
mkdir -p /data/output

# 3- Permissions (root)
chown -R dbuser1:dbuser1 /data
chmod -R 770 /data

# 4- Retourner en dbuser1
ssh dbuser1@localhost

# 5- lancer le container
podman run -d --name <container_name> -v /data/input:/<volcontainer_input>:Z -v /data/output:/<volcontainer_output>:Z pdfconvert

# Vérification
podman ps


# ========================= CRÉER LE service ============================

# 1- En root 
loginctl enable-linger dbuser1

# 2- En dbuser1 (apres ssh dbuser1@localhost)
mkdir -p ~/.config/systemd/user
cd ~/.config/systemd/user

# 3- generer le service
podman generate systemd --name pdfconvertor --files --new

# Activer et démarrer le service 
systemctl --user daemon-reload
systemctl --user enable --now container-pdfconvertor.service






























