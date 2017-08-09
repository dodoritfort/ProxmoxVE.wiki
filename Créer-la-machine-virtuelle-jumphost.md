# Créer la machine virtuelle jumphost

## Télécharger l'image ISO

Se connecter en SSH sur le serveur.

Se render dans le dossier /var/lib/vz/template/iso.

> cd /var/lib/vz/template/iso/

Se rendre sur le site Debian [https://www.debian.org/distrib/netinst](https://www.debian.org/distrib/netinst) pour récupérer le lien vers la dernière image ISO de la version netinstall.

Télécharger l'image.

> sudo wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-9.1.0-amd64-netinst.iso