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

## Créer la machine virtuelle

Se rendre sur l'interface web de Proxmox et cliquer sur le bouton `Créer VM`.

```
Onglet Général - Nom : firewall
Onglet CD/DVD - Image ISO : pfSense-CE-2.3.4-RELEASE-amd64.iso
Onglet OS - Autre types d'OS
Onglet Disque Dur - Taille du disque (GB) : 20G
Onglet CPU - Sockets & Coeurs : 1
Onglet Mémoire - Mémoire (MB) : 512
Onglet Réseau - Accès par pont - Pont : vmbr2
```

Sélectionner la machine virtuelle `firewall` puis cliquer sur `Matériel`.

Cliquer sur le bouton `Ajouter` puis `Carte réseau`. Séletionner le pont `vmbr3` et terminer en cliquant sur `Ajouter`.

## Installer pfSense