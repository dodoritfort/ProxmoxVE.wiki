# Créer une machine virtuelle OpenBSD 6.0

## Paramétrer le réseau sur Proxmox

Se connecter au serveur en SSH.

Modifier le fichier `/etc/network/interfaces`.

> sudo nano /etc/network/interfaces

Et ajouter le code suivant dedans.

```
auto vmbr2
iface vmbr2 inet static
	address 10.99.0.254
	netmask 255.255.255.0
	bridge_ports none
	bridge_stp off
	bridge_fd 0
	post-up echo 1 > /proc/sys/net/ipv4/ip_forward
	post-up iptables -t nat -A POSTROUTING -s '10.99.0.0/24' -o vmbr0 -j MASQUERADE
	post-down iptables -t nat -D POSTROUTING -s '10.99.0.0/24' -o vmbr0 -j MASQUERADE
	post-up iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 1022 -j DNAT --to 10.99.0.1:22
	post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 1022 -j DNAT --to 10.99.0.1:22
```

Redémarrer le serveur.

> sudo reboot

## Créer la machine virtuelle dans Proxmox

Se rendre sur l'interface Proxmox https://votreserveur:8006/.

Cliquer sur le bouton `Créer VM`.

```
Onglet Général
- Nom : OpenBSD

OS
- Cocher : Autre types d'OS

CD/DVD
- Stockage : local
- Image ISO : install60.iso

Disque-dur
- Taille du disque (GB) : 100

Réseau
- Accès par pont
- Pont : vmbr2

Confirmation
- Terminé
```

## Démarrer la machine virtuelle

Sous `Datacenter` \ `nsxxxxxx`, clique-droit sur `OpenBSD` puis **Démarrer**.

Se rendre ensuite sur l'onglet `Console` pour accéder à l'affichage graphique.

