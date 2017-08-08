# Installer ProxmoxVE sur un serveur Kimsufi

Proxmox Virtual Environment est une solution de virtualisation KVM qui offre en plus la possibilité de créer des conteneurs avec LXC. Le système d'exploitation est lui-même basé sur Debian.

Le serveur possède une interface d'administration web fonctionnant sur le port 8006.

Site officiel : [https://www.proxmox.com/](https://www.proxmox.com/)

***

1. Se rendre sur l'interface Kimsufi du serveur.
2. Cliquer sur le bouton `Réinstaller`.
3. Sous `Template`, sélectionner `VPS Proxmox VE 5 (ZFS) (BETA) (64bits)`.
4. Choisir la langue `Français`.
5. Cocher le bouton `Installation personnalisée`.
6. Cliquer sur le bouton `Suivant`.
7. Par défaut, laisser le schéma de partition proposé et cliquer à nouveau sur le bouton `Suivant`.
8. Définir le `Hostname personnalisé`.
9. Si pas d'autres personnalisation à effectuer, cliquer sur le bouton `Suivant`.
10. Et enfin sur le bouton `Confirmer`.

L'installation prendra quelques minutes en fonction de la configuration du serveur.

Une fois l'installation terminée, un mail est envoyé à l'adresse spécifié lors de la création du compte chez Kimsufi contenant les identifiants de connexion.