# ===== Option 1 : tout en mode texte =====
-> nmtui 
en fin faire désactivé pour ens160 puis activé 

# ===== Option 2 : nmcli, une commande par paramètre =====

# Hostname
-> hostnamectl set-hostname node1.domainX.example.com

# Configuration
-> nmcli connection modify ens160 ipv4.method manual
-> nmcli connection modify ens160 ipv4.addresses 172.24.10.10/24
-> nmcli connection modify ens160 ipv4.gateway 172.24.10.254
-> nmcli connection modify ens160 ipv4.dns 172.24.10.254
-> nmcli connection modify ens160 ipv4.dns-search domainX.example.com

# Redémarrer la connexion
-> nmcli connection down ens160
-> nmcli connection up ens160