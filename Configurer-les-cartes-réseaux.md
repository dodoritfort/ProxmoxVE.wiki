# Configurer les cartes réseaux

Sur l'interface Proxmox, cliquer sur le `noeuds` puis se rendre sur `System\Réseau`.

## Création de la carte WAN

Cliquer sur le bouton `Créer` puis sélectionner `Linux Bridge`. 

Entrer le nom `vmbr2`, adresse IP `10.0.0.254` puis le masque `255.255.255.0`. 

## Création de la carte LAN

Cliquer à nouveau sur le bouton `Créer` puis sélectionner `Linux Bridge`. 

Entrer le nom `vmbr3`, adresse IP `192.168.1.254` puis le masque `255.255.255.0`. 

Pour valider ces modifications, cliquer sur le bouton `Redémarrer` en haut à droite de l'interface. Ceci redémarrera le serveur pour la prise en compte de ces modifications.

## Configuration des deux cartes réseaux

Une fois le serveur redémarré, s'y connecter en SSH.

Editer le fichier de configuration réseau. 

> sudo nano /etc/network/interfaces

Puis repérer les lignes `auto vmbr2` et `auto vmbr 3` puis les remplacer tel que ci-dessous. 

```
auto vmbr2
iface vmbr2 inet static
        address  10.0.0.254
        netmask  255.255.255.0
        bridge_ports none
        bridge_stp off
        bridge_fd 0
 
        # IP Forwarding
        post-up echo 1 > /proc/sys/net/ipv4/ip_forward
 
        # Masquerade
        post-up iptables -t nat -A POSTROUTING -s '10.0.0.0/24' -o vmbr0 -j MASQUERADE
        post-down iptables -t nat -D POSTROUTING -s '10.0.0.0/24' -o vmbr0 -j MASQUERADE
 
        # Port forwarding
        post-up   iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 0:8005       -j DNAT --to 10.0.0.1
        post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 0:8005       -j DNAT --to 10.0.0.1
                # Port 8006 reserved for Proxmox
        post-up   iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 8007:9021    -j DNAT --to 10.0.0.1
        post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 8007:9021    -j DNAT --to 10.0.0.1
                # Port 9022 reserved for SSH on Proxmox server
        post-up   iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 9023:65535 -j DNAT --to 10.0.0.1
        post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 9023:65535 -j DNAT --to 10.0.0.1
 
auto vmbr3
iface vmbr3 inet static
        address  10.0.0.254
        netmask  255.255.255.0
        bridge_ports none
        bridge_stp off
        bridge_fd 0
```

Pour valider ces modifications, cliquer une nouvelle fois sur le bouton `Redémarrer` en haut à droite.