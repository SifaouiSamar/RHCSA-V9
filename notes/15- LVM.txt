# ========================= QUESTION SWAP =========================

1. Vérifier le disque et l'espace libre     lsblk

2. Créer la partition                       fdisk /dev/sda
     n          nouvelle partition
     p          primaire
     Entrée     numéro de partition (défaut)
     Entrée     premier secteur (défaut)
     +512M      taille
     t          changer le type (le numéro de partition est choisi tout seul s'il n'y en a qu'une)
     82         Linux swap  (L affiche la liste des codes)
     w          écrire et quitter

3. Relire la table de partitions            partprobe /dev/sda

4. Formater en swap                         mkswap /dev/sda1

5. Montage permanent                        vim /etc/fstab
     UUID=<uuid>   none   swap   defaults   0 0
   (UUID : affiché par mkswap, ou blkid /dev/sda1)

6. Recharger systemd et activer             systemctl daemon-reload
                                            swapon -a

7. Vérifier                                 swapon --show
                                            free -m

# ========================= LVM =========================
(on suppose qu'il nous donne vg=16M et lv=81 PE )

1- fdisk /dev/sda
n
p
(entrée)
(entrée)
+1500M  ( vg en Mo * lv en PE )(16M*81PE=1296Mo on met un peux plus pour le system de fichier )
t
(entrée)
8e
w
2-partprobe /dev/sda
3- pvcreate /dev/sda2
4- vgcreate -s 16M VG /dev/sda2  (16M c'est un PE du vg) si il nous donne le size complet 160Mo et le PE=16M on ecrit le PE seulement )
5- lvcreate -l 81 -n LV VG (ou on peut mettre directement -L en Mo)
6- formatage : mkfs.xfs /dev/VG/LV
7- mkdir /data
8- echo "/dev/VG/LV /data xfs defaults 0 0" >> /etc/fstab
9- systemctl daemon-reload
10- mount -a

verification :
df -h /data




# ========================= EXTENDRE =========================
Extendre il veux apres l'exted on avoir entre 1300 et 1316 Mo

1- on calcule ce qu'il nous donne 
on a au debut 81 PE * 16Mo = 1296Mo
maintenant on doit avoir entre 1300 et 1316 Mo

donc 82*16=1312Mo
83*16=1328 or pas demandé !
donc on prend 82

lvextend -r -l 82 /dev/VG/LV  (le -r pour extendre directement le systeme de fichier)

on peux faire -l pour ecrire size avec PE ou bien -L pour ecrire directement en Mo 

lvextend -r -L 1312M /dev/VG/LV
