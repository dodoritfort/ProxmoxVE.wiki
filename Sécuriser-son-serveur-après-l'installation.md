# Sécuriser son serveur après l'installation

Se connecter au serveur en SSH.

## Sécuriser son accès SSH

Ouvrir le fichier de configuration du serveur SSH.

> sudo nano /etc/ssh/sshd_config

Changer le port SSH de `22` par le port `9022` par exemple. 

Passer la ligne `PermitRootLogin` à `no`. 

Redémarrer le service SSH et se reconnecter via le bon port. 

> sudo /etc/init.d/ssh restart

## Mettre à jour le système

Supprimer le dépôt entreprise. 

> sudo sed -i.bak 's|deb https://enterprise.proxmox.com/debian jessie pve-enterprise|\# deb https://enterprise.proxmox.com/debian stretch pve-enterprise|' /etc/apt/sources.list.d/pve-enterprise.list

Ajouter le dépôt no-subscription. 

> sudo echo "deb http://download.proxmox.com/debian stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-sub.list

Mettre à jour la liste des paquets.

> sudo apt-get update

Mettre à jour les paques.

> sudo apt-get upgrade

##  Installer et configurer fail2ban pour protéger l'interface web d'administration

### Introduction

Fail2ban est un logiciel bien utile qui se charge de lire les fichiers logs du serveur afin de détecter des erreurs d'authentification puis crée des règles dans le pare-feu pour bannir l'adresse IP. 

Site officiel : [https://www.fail2ban.org/](https://www.fail2ban.org/) 

### Installation

Installer le logiciel via la commande suivante.

> sudo apt-get install fail2ban

### Configuration

Ajouter le code ci-dessous au fichier /etc/fail2ban/jail.local. 

Editer le fichier `/etc/fail2ban/jail.local`.

> sudo nano /etc/fail2ban/jail.local

Et ajouter le code ci-dessous à ce fichier.

```
[proxmox]
enabled = true
port = https,http,8006
filter = proxmox
logpath = /var/log/daemon.log
maxretry = 3
# 1 hour
bantime = 3600
```

Editer le fichier `/etc/fail2ban/filter.d/proxmox.conf`. 

> sudo nano /etc/fail2ban/filter.d/proxmox.conf

Et y ajouter les lignes suivantes.

```
[Definition]
failregex = pvedaemon\[.*authentication failure; rhost=<HOST> user=.* msg=.*
ignoreregex =
```

Puis redémarrer le service fail2ban afin que celui-ci prenne en compte le modifications. 

> sudo systemctl restart fail2ban