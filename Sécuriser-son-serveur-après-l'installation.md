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

Se déconnecter de l'interface Proxmox puis s'y reconnecter avec les identifiants du nouvel utilisateur.

***

## 4. Sécuriser son accès SSH

***

## 5. Mettre à jour le système

***

## 6. Activer le pare-feu

***