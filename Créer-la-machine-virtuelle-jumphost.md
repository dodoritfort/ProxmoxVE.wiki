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

## Installer Debian

Se rendre sur `Console` puis cliquer sur `Démarrer` pour démarrer la machine virtuelle.

L'installation de Debian va démarrer automatiquement.

```
Installer boot menu : Install
Language : French
Pays : France
Clavier : Français
Nom de machine : jumphost
Domaine :
Mot de passe superutilisateur : xxxxxx
Nom nouvel utilisateur : xxxxxx
Mot de passé nouvel utilisateur : xxxxxx
Méthode de partitionnement : Assisté - utilizer un disque entire
Disque à partitionner : SCSI1 (sda)
Schéma de partitionnement : Tout dans une seule partition
Terminer le partitionnement  et appliquer les changements
Faut-il appliquer les changements sur les disques ? Oui
Faut-il analyser un autre CD ou DVD ? Non
Pays du mirroir de l'archive Debian : France
Miroir de l'archive Debian : ftp.fr.debian.org
Mandataire HTTP :
Souhaitez-vous participer à l'étude de statistique sur l'utilisation des paquets ? Non
Logiciels à installer : environnement de bureau Debian + Xfce + serveur SSH + utilitaires usuels du système
Installer le programme de démarrage GRUB sur le secteur d'amorçage ? Oui
Périphérique où sera installé le programme de démarrage : /dev/sda
Installation terminée: Continuer
```

## Installer x2go pour la prise de contrôle à distance

Se connecter sur le système et ouvrir un `terminal`.

Se connecter en `root`.

> su -

Créer le fichier `x2go.list`.

> nano /etc/apt/sources.list.d/x2go.list

Et y ajouter les lignes suivantes.

```
# X2Go Repository (release builds)
deb http://packages.x2go.org/debian stretch main
# X2Go Repository (sources of release builds)
deb-src http://packages.x2go.org/debian stretch main

# X2Go Repository (nightly builds)
#deb http://packages.x2go.org/debian stretch heuler
# X2Go Repository (sources of nightly builds)
#deb-src http://packages.x2go.org/debian stretch heuler
```

Synchroniser les paquets.

> apt-get update

Installer `x2go-keyring`.

> apt-get install x2go-keyring && apt-get update

Puis installer `x2goserver` et `x2goserver-xsession`.

> apt-get install x2goserver x2goserver-xsession