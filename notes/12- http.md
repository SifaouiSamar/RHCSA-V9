# configuration du port 

dnf install httpd -y

vim /etc/httpd/conf/httpd.conf

changer la ligne listen 80 -> listen 82

semanage port -a -t http_port_t -p tcp 82

firewall-cmd --permanent --add-port=82/tcp

firewall-cmd --reload

systemctl enable --now httpd

systemctl restart httpd

# 1- si il me demande "  will be used to display the content of three pages file1, file2 and file3 "

juste faire :

echo "this is file 1" > /var/www/html/file1

echo "this is file 2" > /var/www/html/file2

echo "this is file 3" > /var/www/html/file3

# pour tester :

curl http://localhost:82/file1

curl http://localhost:82/file2

curl http://localhost:82/file3

----------------------------------------------------------------------

# 2- si me demande de changer le dossier par defaut /var/www/html a /var2/www/html par example :

2.1-cree le dossier 

mkdir -p /var2/www/html

vim /etc/httpd/conf/httpd.conf

changer le nom du dossier /var/www/html -> /var2/www/html dans les deux sections (DocumentRoot , Directory )

semanage fcontext -a -t httpd_sys_content_t "/var2/www/html(/.*)?"

restorecon -R -v /var2/www/html

systemctl enable --now httpd

systemctl restart httpd

----------------------------------------------------------------------

# 3- si il me demande de changer le fichier index.html a file4.html 

3.1- on crée le fichier file4.html d'abord 

	echo "welcome to your training RHCSA" > /var/www/html/file4.html

3.2- on modifie dans le config :

vim /etc/httpd/conf/httpd.conf

changer DirectoryIndex qui contient index.html -> file4.html

systemctl enable --now httpd

systemctl restart httpd

verifier :
curl http://localhost:82/
