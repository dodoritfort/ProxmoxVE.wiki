# Créer un serveur web sous OpenBSD 6.1

## Télécharger l'image ISO

## Créer la machine virtuelle

## Installer OpenBSD 6.1

```
Welcome to the OpenBSD/amd64 6.1 installation program: I
Choose your keyboard layout: fr
System hostname: xxxxxx
Which network interface do you wish to configure? em0
IPv4 address for em0? dhcp
IPv6 address for em0? none
Which network interface do you wish to configure? done
Password for root account? xxxxxx
Start sshd by default? yes
Do you expect to run the X Window System? no
Setup a user? xxxxxx
Password for user xxxxxx? xxxxxx
Allow root ssh login? no
What timezone are you in? Europe/Paris
Which disk is the root disk? wd0
Use (W)hole disk MBR, whole disk (G)PT or (E)dit? whole
Use (A)uto layout, (E)dit auto layout, or create (C)ustom layout? c
> a
partition: [a]
offset: [64]
size: [209712446] 98G
FS type: [4.2BSD]
mount point: [none] /
> a
partition: [b]
offset: [205535584]
size: [4176926]
FS type: [swap]
> q
Write new label? y
Location of sets? http
HTTP proxy URL? none
HTTP Server? ftp.OpenBSD.org
Server directory? pub/OpenBSD/6.1/amd64
Set name(s)? -g* -x*
Set name(s)? bsd.mp
Set name(s)? xbase61.tgz
Set name(s)? xshare61.tgz
Set name(s)? done
CONGRATULATIONS!
```