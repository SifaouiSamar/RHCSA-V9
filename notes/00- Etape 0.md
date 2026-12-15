# ===== 1- l'hote va etre s'ouvrire en multiuser target pour tester faire 

->	systemctl set-default multi-user.target
	reboot

une fenetre noir s'ouvre c'est la meme du l'exam !

# ===== 2- on doit revenir au graphique on fait :

->	systemctl isolate graphical.target

# ===== 3-mais avant il faut changer la langue car dans l'exam le clavier va etre en Français et dans les parametre en anglais 

->	localectl set-keymap fr

# ===== 4-dans le mode graphique connecte en tant que root dés le debut 

->	su -
