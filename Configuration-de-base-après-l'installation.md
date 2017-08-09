# Configuration de base après l'installation

## Changer le mot de passe ''root''

Se connecter en SSH sur le serveur avec les identifiants reçu par mail juste après l'installation de Proxmox VE.

Changer le mot de passe du compte root avec la commande suivante.

> passwd

## Ajouter un utilisateur et lui permettre d'utiliser ''sudo''

> apt-get install sudo

> adduser nom_du_nouvel_utilisateur

> adduser nom_du_nouvel_utilisateur sudo

## Rendre ce nouvel utilisateur administrateur Proxmox

Se rendre sur l'interface Proxmox [https://votreserveur:8006/](https://votreserveur:8006/) et s'y connecter avec le compte root.

Ensuite, créer un groupe appelé `admin`.

Cliquer sur `Datacenter` puis sur `Groupes`. Ensuite cliquer sur le bouton `Créer` et renseigner comme nom `admin`. Valider en cliquant sur le bouton `Créer`.

Cliquer sur `Utilisateurs`, puis sur le bouton `Ajouter` et renseigner le nom de l'utilisateur nouvellement créé. Spécifier aussi que cet utilisateur fait parti du groupe `admin`. Valider en cliquant sur le bouton `Ajouter`.

Ensuite cliquer sur `Permissions` puis sur `Ajouter` et enfin sur `Permission de Groupe`. Dans chemin, noter `/`. Groupe `admin`. Rôle `Administrator`. Cliquer sur `Ajouter`.

Se déconnecter de l'interface Proxmox puis s'y reconnecter avec les identifiants du nouvel utilisateur. 