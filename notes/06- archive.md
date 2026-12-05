# Archiver en gz
tar -czf /dossier/archivee.tar.gz /dossier/a_archiver

# Archiver en bz2
tar -cjf /dossier/archivee.tar.bz2 /dossier/a_archiver



# Extraire dans le dossier courant
tar -xzf /dossier/archivee.tar.gz
tar -xjf /dossier/archivee.tar.bz2



# Extraire dans un dossier précis
tar -xzf /dossier/archivee.tar.gz -C /dossier_destination
tar -xjf /dossier/archivee.tar.bz2 -C /dossier_destination


