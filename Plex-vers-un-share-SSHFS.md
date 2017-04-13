Plex vers un share SSHFS

> pkg install fusefs-sshfs

> sshfs -o allow_other user@10.xx.xx.x:folder /media/multimedia

A tester ensuite :
> sudo find /media/multimedia -type d -print -exec chmod 755 {} \;
> sudo find /media/multimedia -type f -print -exec chmod 644 {} \;
