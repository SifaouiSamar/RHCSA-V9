# Installer et activer tuned

1- dnf install tuned -y

2- systemctl enable --now tuned

# si te demande recommanded :

3- tuned-adm profile $(tuned-adm recommend)

# si un autre profile (par example aws)

3- tuned-adm profile aws



# verification :

tuned-adm active

tuned-adm verify
