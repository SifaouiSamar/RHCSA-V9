1- Reset + clique sur Echap pour afficher GRUB

2- Appuyer sur "e" sur la première entrée

3- Aller à la fin de la ligne qui commence par "linux" et ajouter : rd.break
Linux ----------------
-----------rd.break

4- Ctrl + x pour démarrer

5- mount -o remount,rw /sysroot

6- chroot /sysroot

7- passwd root

8- touch /.autorelabel

9-exit

10-exit