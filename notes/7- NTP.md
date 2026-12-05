# 1- Installer chrony
dnf install chrony -y


# 2- s'avoir votre addresse :
ip addr


# 3- Éditer la config
vim /etc/chrony.conf
# Mettre en commentaire les lignes "pool ..." ou "server ..." existantes
# Ajouter :
server 172.25.250.129 iburst


# 4- Démarrer et activer
systemctl enable --now chronyd
systemctl restart chronyd


# Vérification
chronyc sources -v