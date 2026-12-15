# Éditer la crontab de l'utilisateur courant
crontab -e

# Crontab d'un autre utilisateur (en root)
crontab -u julien -e

# Format : 
  *	*	* *	*	logger -p loc.info "wt"
            
minute heure jour_du_mois mois jour_semaine commande


# Toutes les 5 minutes
*/5 * * * * /chemin/script.sh

# Lundi au vendredi à 8h
0 8 * * 1-5 /chemin/script.sh

# Le 1er de chaque mois à minuit
0 0 1 * * /chemin/script.sh

# Dimanche à 23h
0 23 * * 0 /chemin/script.sh

# Lundi, mercredi et vendredi à 6h15
15 6 * * 1,3,5 /chemin/script.sh


# Vérification
systemctl enable --now crond
crontab -l
crontab -u julien -l
