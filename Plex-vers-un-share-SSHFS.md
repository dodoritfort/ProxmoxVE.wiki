Plex vers un share SSHFS

> sshfs -o allow_other _rtorrent@10.99.0.3:Telechargements/download /media/multimedia

A tester ensuite :
> sudo find /media/multimedia -type d -print -exec chmod 755 {} \;
> sudo find /media/multimedia -type f -print -exec chmod 644 {} \;
