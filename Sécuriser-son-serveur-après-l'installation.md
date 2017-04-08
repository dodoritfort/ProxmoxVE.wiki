# Sécuriser son serveur après l'installation

1. Changer le mot de passe `root`
2. Ajouter un utilisateur et lui permettre d'utiliser `sudo`
3. Rendre ce nouvel utilisateur administrateur Proxmox
4. Sécuriser son accès SSH
5. Mettre à jour le système
6. Activer le pare-feu

***

## 1. Changer le mot de passe `root`

Se connecter en SSH sur le serveur avec les identifiants reçu par mail juste après l'installation de Proxmox VE.

Changer le mot de passe du compte `root` avec la commande suivante.

> passwd

***

## 2. Ajouter un utilisateur et lui permettre d'utiliser `sudo`

> apt-get install sudo

> adduser nouvelutilisateur

> adduser nouvelutilisateur sudo

***

## 3. Rendre ce nouvel utilisateur administrateur Proxmox

Se rendre sur l'interface Proxmox : https://votreserveur:8006/ et s'y connecter avec le compte `root`.

Ensuite, créer un groupe appelé `admin`.

Cliquer sur `Groupes`, puis sur le bouton `créer` et renseigner comme nom `admin`. Valider en cliquant sur le bouton `créer`.

Cliquer sur `Utilisateurs`, puis sur le bouton `Ajouter` et renseigner le nom de l'utilisateur nouvellement créé. Spécifier aussi que cet utilisateur fait parti du groupe `admin`. Valider en cliquant sur le bouton `Ajouter`.

Ensuite cliquer sur `Permissions`. Dans chemin, noter `/`. Groupe `admin`. Rôle `Administrator`. Cliquer sur `Ajouter`.

Se déconnecter de l'interface Proxmox puis s'y reconnecter avec les identifiants du nouvel utilisateur.

***

## 4. Sécuriser son accès SSH

> sudo nano /etc/ssh/sshd_config

Changer le port SSH de `22` vers le port `9022` par exemple.

Passer la ligne `PermitRootLogin` à `no`.

Redémarrer le service SSH et se reconnecter via le bon port.

> sudo /etc/init.d/ssh restart

***

## 5. Mettre à jour le système

Se connecter en SSH sur le serveur, puis passer en `root`.

> su -

Supprimer le dépôt entreprise.

> sed -i.bak 's|deb https://enterprise.proxmox.com/debian jessie pve-enterprise|\# deb https://enterprise.proxmox.com/debian jessie pve-enterprise|' /etc/apt/sources.list.d/pve-enterprise.list

Ajouter le dépôt no-subscription.

> echo "deb http://download.proxmox.com/debian jessie pve-no-subscription" > /etc/apt/sources.list.d/pve-no-sub.list

> apt-get update

> apt-get upgrade

***

## 6. Activer le pare-feu

Avant toute chose, pour éviter de se bloquer soit-même, il est important d'accepter les connections sur le port 8006 pour l'interface web ainsi que le port 9022 pour l'accès en SSH.



***