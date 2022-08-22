# Installation
Malheureusement, nous n’avons pas pu mettre en production notre projet contrairement à notre volonté. Néanmoins, nous avons fait tout notre possible pour le mettre en place. Vous retrouverez la liste ci-dessous pour l'installation de Sensoria.
Tout d’abord il faut sécuriser le VPS en bloquant l’accès au port depuis l’extérieur.

## Instructions
Voici les commandes pour sécuriser le VPS : 

1. **fail2ban**

> Installation de `fail2ban` qui permet de bannir les plusieurs tentatives infructueuses de connections.
Apt-get install fail2ban
(pas besoin de modifier le fichier conf sur pour les ban il est efficace d’origine)

2. **sécurisation du SSH**

> Tout d’abord, il faut désactiver la connexion root et changer le port ssh
`Nano /etc/ssh/sshd_config`
Changer le permit root login en No
Changer le port ssh (dans notre cas 49222)

3. **blocages des ports avec ufw.**

> (si il est pas installer par défaut: `sudo apt install ufw`)
Pour autoriser les ports : `sudo ufw allow [numero du port]`
(nous laissons que les ports essentiels 443 et 49222)

4. **installation de Ngnix**

`apt-get install Ngnix`

5. **installation de NodeJS et de npm**

`sudo apt install nodejs npm -y`

6. **envoi du projet**
> Plusieurs possibilités, Nous avons opté pour un download de la branche et un envoi en sftp :
Le sftp sécurise la transmission des données et fonctionne avec notre serveur ssh (pas de serveur de fichier à implémenter) 
Nous avons utilisé un client ftp Filezilla et utilisé nos identifiants de connexion ssh.

 

7. **Configuration de Ngnix.**

> Pour configurer Nginx, il faut update : 
`Nano /etc/nginx/sites-available/wwwsensoriabe`

```
upstream wwwsensoriabe {
    server localhost:3000;
}
server {
    listen 80;
    listen [::]:80; 
    server_name www.sensoria.be;
    location / {
        proxy_pass http://wwwsensoriabe;
    }
```

> Il faut ensuite créer un lien symbolique avec la commande 
`Sudo ln -s /etc/nginx/sites-available/wwwsensoriabe /etc/nginx/ sites-enabled/wwwsensoriabe`

Nous vérifions si la configuration est correcte grâce à 
`sudo nginx -t `

Nous redémarrons ensuite le service Ngnix grâce à la commande :
`sudo services Ngnix reload`

8. **mise en place du Https**

> Installation de CertBot
`Apt-install cerbot python-certbot-nginx` 
(si vous avez pas python `apt-get install python`)

Exécuter la commande :
`Cerbot –ngnix` (suivre les indications et répondre aux questions)
Cerbot redirige le port 80 vers 443.

9. **installation de forever** 

> En cas de plantage node js forever va redémarrer un process et kill celui qui a subit un crash.
```
Npm install forever -g 
forever start index.js
```

Normalement, le projet est opérationnel.