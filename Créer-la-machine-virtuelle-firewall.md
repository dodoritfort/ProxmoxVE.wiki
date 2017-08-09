# Créer la machine virtuelle firewall

## Télécharger l'ISO de pfSense

Se connecter au serveur en SSH.

Se render dans le dossier `/var/lib/vz/template/iso`.

> cd /var/lib/vz/template/iso/

Récupérer le lien de la dernière version de pfSense sur leur site [https://www.pfsense.org/download/](https://www.pfsense.org/download/).

Télécharger l'image.

> sudo wget https://frafiles.pfsense.org/mirror/downloads/pfSense-CE-2.3.4-RELEASE-amd64.iso.gz

Décompresser ensuite l'image.

> sudo gunzip pfSense-CE-2.3.4-RELEASE-amd64.iso.gz

## Créer la machine virtuelle

Se rendre sur l'interface web de Proxmox et cliquer sur le bouton `Créer VM`.

```
Onglet Général - Nom : firewall
Onglet CD/DVD - Image ISO : pfSense-CE-2.3.4-RELEASE-amd64.iso
Onglet OS - Autre types d'OS
Onglet Disque Dur - Taille du disque (GB) : 20G
Onglet CPU - Sockets & Coeurs : 1
Onglet Mémoire - Mémoire (MB) : 512
Onglet Réseau - Accès par pont - Pont : vmbr2
```

Sélectionner la machine virtuelle `firewall` puis cliquer sur `Matériel`.

Cliquer sur le bouton `Ajouter` puis `Carte réseau`. Séletionner le pont `vmbr3` et terminer en cliquant sur `Ajouter`.

## Installer pfSense

Se rendre sur `Console` puis cliquer sur `Démarrer` pour démarrer la machine virtuelle.

L'installation de pfSense va démarrer automatiquement.

```
Accept these Settings
Quick/Easy Install
OK
Standard Kernel
Reboot
```
## Configurer pfSense

Une fois que le système à redémarré, appuyer sur la `touche 2` soit `Set interface(s) IP address`.

> 2

```
Enter the number of the interface you wish to configure: 1
Configure IPv4 address WAN interface via DHCP? (y/n) n
Enter the new WAN IPv4 address. Press <ENTER> for none: 10.0.0.1
Enter the new WAN IPv4 subnet bit count (1 to 31): 24
For a WAN, enter the new WAN IPv4 upstream gateway address: 10.0.0.254
Configure IPv6 address WAN interface via DHCP6? (y/n) n
Enter the new WAN IPv6 address. Press <ENTER> for none: ENTER
Do you want to revert HTTP as the webConfigurator protocol? (y/n) n
Press <ENTER> to continue.
```

On doit ainsi voir d'afficher ceci ou em0 est vmrb2 et em1 est vmbr3.

```
WAN (wan) -> em0 -> v4: 10.0.0.1/24
LAN (lan) -> em1 -> v4: 192.168.1.1/24
```

Tester que la configuration soit opérationnelle en effectuant un ping.

Appuyer sur la touche `7` soit `Ping host`.

> 7

> Enter a host name or IP address: google.com