# Créer la machine virtuelle firewall

## Télécharger l'ISO de pfSense

Se connecter au serveur en SSH.

Se render dans le dossier `/var/lib/vz/template/iso`.

> cd /var/lib/vz/template/iso/

Récupérer le lien de la dernière version de pfSense sur leur site [https://www.pfsense.org/download/](https://www.pfsense.org/download/).

Télécharger l'image.

> sudo wget https://frafiles.pfsense.org/mirror/downloads/pfSense-CE-2.3.4-RELEASE-amd64.iso.gz

Décompresser ensuite l'image.

> sudo gunzip pfSense-CE-2.3.4-RELEASE-amd64.iso.gz