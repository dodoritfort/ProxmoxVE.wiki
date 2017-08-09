# Créer la machine virtuelle jumphost

## Télécharger l'image ISO

Se connecter en SSH sur le serveur.

Se rendre dans le dossier /var/lib/vz/template/iso.

> cd /var/lib/vz/template/iso/

Se rendre sur le site Debian [https://www.debian.org/distrib/netinst](https://www.debian.org/distrib/netinst) pour récupérer le lien vers la dernière image ISO de la version netinstall.

Télécharger l'image.

> sudo wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-9.1.0-amd64-netinst.iso

## Créer la machine virtuelle

Se rendre sur l'interface web de Proxmox et cliquer sur le bouton  `Créer VM`.

```
Onglet Général - Nom : jumphostex
Onglet CD/DVD - Image ISO : debian-9.1.0-amd64-netinst.iso
Onglet OS - Autre types d'OS
Onglet Disque Dur - Taille du disque (GB) : 20G
Onglet CPU - Sockets : 1
Onglet CPU - Coeurs : 4
Onglet Mémoire - Mémoire (MB) : 4096
Onglet Réseau - Accès par pont - Pont : vmbr3
```