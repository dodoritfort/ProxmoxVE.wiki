# Créer une machine virtuelle OpenBSD 6.0

## Introduction

L'objectif est de créer une machine virtuelle OpenBSD 6.0 avec une seule partition et d'utiliser cette machine avec NextCloud.

Il faudra que cette machine virtuelle soit accessible en SSH depuis l'extérieur.

## Paramétrer le réseau sur Proxmox

### Objectif(s)

Créer un pont réseau `vmbr2` et un réseau personnel `10.99.0.0/24`, sans DHCP.

Accéder à la machine virtuelle en SSH depuis n'importe où.

### Action(s)

Se connecter au serveur en SSH.

Modifier le fichier `/etc/network/interfaces`.

> sudo nano /etc/network/interfaces

Et ajouter le code suivant dedans.

```
auto vmbr2
iface vmbr2 inet static
        address 10.99.0.254
        netmask 255.255.255.0
        bridge_ports none
        bridge_stp off
        bridge_fd 0
        post-up echo 1 > /proc/sys/net/ipv4/ip_forward
        post-up iptables -t nat -A POSTROUTING -s '10.99.0.0/24' -o vmbr0 -j MASQUERADE
        post-down iptables -t nat -D POSTROUTING -s '10.99.0.0/24' -o vmbr0 -j MASQUERADE
        # Routage SSH
        post-up iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 1022 -j DNAT --to 10.99.0.1:22
        post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 1022 -j DNAT --to 10.99.0.1:22
        # Routage HTTPS
        post-up iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 80 -j DNAT --to 10.99.0.1:80
        post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 80 -j DNAT --to 10.99.0.1:80
        post-up iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 443 -j DNAT --to 10.99.0.1:443
        post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 443 -j DNAT --to 10.99.0.1:443
        # Routage BDD
        post-up iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 3306 -j DNAT --to 10.99.0.1:3306
        post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 3306 -j DNAT --to 10.99.0.1:3306
```

Redémarrer le serveur.

> sudo reboot

## Créer la machine virtuelle dans Proxmox

Se rendre sur l'interface Proxmox https://votreserveur:8006/.

Cliquer sur le bouton `Créer VM`.

```
Onglet Général
- Nom : OpenBSD

OS
- Cocher : Autre types d'OS

CD/DVD
- Stockage : local
- Image ISO : install60.iso

Disque-dur
- Taille du disque (GB) : 100

Réseau
- Accès par pont
- Pont : vmbr2

Confirmation
- Terminé
```

## Démarrer la machine virtuelle

Sous `Datacenter` \ `nsxxxxxx`, clique-droit sur `OpenBSD` puis **Démarrer**.

Se rendre ensuite sur l'onglet `Console` pour accéder à l'affichage graphique.

## Installation de OpenBSD

Voici le déroulement de l'installation.

> I(nstall)

> Keyboard layout : fr

> System hostname : openbsd

> Network interface to configure : [em0]

> IPv4 : 10.99.0.1

> Netmask : 255.255.255.0

> IPv6 : [none]

> [done]

> Default IPv4 route : 10.99.0.254

> DNS domain name : votredomaine.fr

> DNS nameserver : 213.186.33.99

> Password for root : 

> Start sshd by default ? [yes]

> Do you expect ro un the X Window System : no

> Setup a user : [no]

> Allow root ssh login : [no]

> What timezone : [Europe/Paris]

> Which disk : [wd0]

> Use (W)hole disk MBR : [whole]

> Use (C)ustomer layout : c

> a

> Partition [a]

> Offset : [64]

> Size : [67103441]

> FS type : [4.2BSD]

> Mount point : /

> w

> q

> Location of sets : [http]

> HTTP Proxy URL : [none]

> HTTP Server : [ftp.fr.openbsd.org]

> Server directory : [pub/OpenBSD/6.0/amd64]

> Set name(s) ?

> bsd.mp

> -g* -x*

> xbase60.tgz

> xshare60.tgz

> Set name(s) : [done]

> Location of sets : [done]

> CONGRATULATIONS!

## Documentation

[https://servernetworktech.com/2012/12/proxmox-and-using-nat-with-a-virtual-machine/](https://servernetworktech.com/2012/12/proxmox-and-using-nat-with-a-virtual-machine/)

[http://help.ovh.co.uk/Proxmox](http://help.ovh.co.uk/Proxmox)