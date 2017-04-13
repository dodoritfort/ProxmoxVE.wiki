# Plex vers un share SSHFS sur un autre serveur (ex: VM)

> pkg install fusefs-sshfs

> nano /etc/rc.conf

```
fusefs_enable="YES"
```

> nano /boot/loader.conf

```
fuse_load="YES"
```

> mkdir /media/multimedia

> sshfs -o allow_other user@IP_SERVEUR:folder/ /media/multimedia

***

A tester ensuite :
> sudo find /media/multimedia -type d -print -exec chmod 755 {} \;
> sudo find /media/multimedia -type f -print -exec chmod 644 {} \;
