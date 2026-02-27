# TP3 : Sécurisation des VPS

Noms des auteurs :  LELIEVRE Léo
Date de réalisation : 18/02/2026
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [x] Mettre à jour le système d'exploitation  
```console
sudo apt update && sudo apt upgrade
```  
cette commande met a jour debian
- [x] Modifier le port d'écoute SSH par défaut.  
```console
sudo nano /etc/ssh/sshd_config
```  
cette commande permet de rentrer dans le fichier de configuration ssh.  
```console
#Port 22
#AddressFamily any
#ListenAddress 0.0.0.0
```  
voici ce qu'on trouve dans le fichier de configuration il suffit d'enlever le commentaire et de modifier le port en un plus sécurisé.  
- [x] Créer un utilisateur avec des droits restreints  
```console
sudo adduser username
```  
Cette commande crée un nouvel utilisateur.  
```console
sudo usermod -aG sudo username
sudo usermod -aG docker username
```  
Ces 2 commandes permettent d'ajouter l'utilisateur au groupe _sudo_ et au groupe _docker_. Ensuite on s'assure qu'on arrive a se connecter au nouvel utilisateur en sortant du vps et en se reconnectant au nouvel utilisateur.  
- [x] Désactiver l'accès SSH de l'utilisateur ```root```  
```console
sudo nano /etc/ssh/sshd_config
```    
On rentre dans le fichier de configuration. on cherche la ligne `PermitRootLogin` on change son état a no et on enlève le commentaire.
- [x] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)  
```console
sudo apt install ufw
sudo ufw status
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo allow portSSH/tcp
sudo allow 53/tcp
sudo allow 53/udp
```
D'abord j'installe ufw qui permet de setup le pare-feu. Ensuite, je regarde le status pour voir si le pare-feu est bien éteint.  
Pour les ports j'empeche d'abord quoi que ce soit de rentrer sur n'importe quel port et j'authorise tout a sortir de n'importe ou.  
J'authorise mon port ssh a communiquer. J'authorise aussi le port 53 a communiquer pour le dns.
- [x] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
```console
[DEFAULT]
bantime = 20m
findtime = 10m
maxretry = 5

[sshd]
enabled = true
port = 62820
filter = sshd
backend = systemd
```

## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 