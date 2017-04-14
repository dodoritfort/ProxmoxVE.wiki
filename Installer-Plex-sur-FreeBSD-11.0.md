# Installer Plex sur FreeBSD 11.0

Installer le paquet plexmediaserver.

> pkg install plexmediaserver

Démarrer manuellement plexmediaserver.

> service plexmediaserver start

> /usr/local/etc/rc.d/plexmediaserver start

Permettre à plexmediaserver de démarrer automatiquement au boot.

> nano /etc/rc.conf

```
plexmediaserver_enable="YES"
```

Vérifier qu'il est bien démarrer à l'aide de l'un des commandes suivantes.

> service plexmediaserver status

> /usr/local/etc/rc.d/plexmediaserver status

> ps -aux | grep plex

Pour activer ce serveur sur le compte Plex, il faut s'y connecter via l'adresse locale. Étant donné que plexmediaserver est installé sur un serveur et non sur l'ordinateur, il faut créer un tunnel SSH.

```
Ouvrir le logiciel PUTTY

Session
     Host Name : Adresse IP du serveur sous FreebSD
     Port : Port de connexion SSH
Connexion
     SSH
          Tunnels
               Source port : 1337 (Port sur lequel on se connecte (doit être ouvert sur le routeur ADSL))
               Destination : 127.0.0.1:32400

Cliquer sur le bouton ADD.

Cliquer sur le bouton OPEN pour ouvrir la connexion SSH et s'identifier sur le serveur.
```

Se rendre ensuite à l'adresse http://127.0.0.1:1337/web et suivre les étapes à l'écran.