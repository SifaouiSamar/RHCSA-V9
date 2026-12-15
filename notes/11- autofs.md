# client :

=> dnf install -y autofs nfs-utils 

=> mkdir -p /node2

=> echo "/node2 /etc/auto.misc" >> /etc/auto.master

=> echo "anna -fstype=nfs,rw,sync node1:/node1/anna" >> /etc/auto.misc

=> systemctl enable --now autofs

=> systemctl restart autofs 





# verification :

=> showmount -e node1

=> su - anna

=> pwd
