serveur :

useradd -u 5003 -d /node1/anna -m anna
echo anna | passwd --stdin anna
dnf install -y nfs-utils
systemctl enable --now nfs-server

echo "/node1/anna *(rw,sync)" >> /etc/exports
exportfs -rav
firewall-cmd --permanent --add-service={nfs,mountd,rpc-bind}
firewall-cmd --reload
	


client :

useradd -u 5003 -d /node2/anna -M anna
echo anna | passwd --stdin anna
dnf install -y autofs nfs-utils
mkdir -p /node2
echo "/node2 /etc/auto.misc" >> /etc/auto.master
echo "anna -fstype=nfs,rw,sync node1:/node1/anna" >> /etc/auto.misc
systemctl enable --now autofs
systemctl restart autofs 


verification :

showmount -e node1
su - anna
pwd