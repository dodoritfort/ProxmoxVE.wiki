# Plex vers un share SSHFS sur un autre serveur (ex: VM)

Installer le paquet suivant pour pouvoir faire un montage SSHFS.

> pkg install fusefs-sshfs

_Sous OpenBSD, il faut installer le paquet `sshfs-fuse`_

Permettre à FuseFS de démarrer automatiquement au boot.

> nano /etc/rc.conf

```
fusefs_enable="YES"
```

Charger manuellement le module fuse.ko utilisé par FuseFS.

> kldload fuse.ko

Permettre au module fuse.ko de démarrer automatiquement au boot.

> nano /boot/loader.conf

```
fuse_load="YES"
```

Créer le répertoire qui servira de point de montage.

> mkdir /media/multimedia

Monter le répertoire distant sur notre point de montage.

> sshfs -o allow_other user@IP_SERVEUR:folder/ /media/multimedia

***

A tester ensuite pour avoir les droits d'exécution.

> sudo find /media/multimedia -type d -print -exec chmod 755 {} \;

> sudo find /media/multimedia -type f -print -exec chmod 644 {} \;

***

Documentation : [https://www.freebsd.org/cgi/man.cgi?query=sshfs](https://www.freebsd.org/cgi/man.cgi?query=sshfs)