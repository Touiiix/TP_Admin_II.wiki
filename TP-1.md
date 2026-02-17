Noms des auteurs :  Lelievre Léo
Date de réalisation : 11/02/2026


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande?  

1. Docker contacte Docker daemon.
2. Docker daemon vérifie si l'image est présente localement si non elle est téléchargée sinon on passe a l'étape suivante
3. Docker daemon crée le container et lance le programme
4. on récupère l'output du programme

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ?  
**d57564daf909**
2. Quel est son nom ?  
**dreamy_goldberg**
3. Quel est son état ?  
**Exited**
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  
**hello-world:latest** l'image provient de **library/hello-world**
5. Quelle commande le container a-t-il exécuté?  
**/hello**

6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 
**Oui elles sont affichées en clair sur l'application**
### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant?  
Je vois un tableau avec comme informations : l'image, l'identifiant, le stockage utilisé par l'image, la taille du contenu en kB et une colonne extra.  
L'image est une sorte de template du programme alors que le conteneur est est une instance de l'image.

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
La différence est que dans l'interface graphique il y a le temps écoulé depuis la création de l'image, il n'y a pas la colonne extra et il n'y a pas la taille du contenu. On trouve seulement l'espace de stockage utilisé par l'image.

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque!  
La commande est `docker rmi "nom de l'image"` ou bien si l'image est utilisée par un conteneur `docker rmi -f "nom de l'image"`

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus?  
l'option `i` permet d'envoyer des commandes au conteneur et l'option `t` permet de connecter le terminal utilisé a l'entrée et la sortie du conteneur. Cela permet d'utilisé le conteneur comme si c'etait un cmd classique.  

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
la commande `bash`  

3. Dans le container, quels sont les processus présents?  Et leurs PIDs?  
Il y a le processus `bash` avec le PID 1 et il y a le processus `ps aux` avec le PID 10  

4. Avec quel utilisateur êtes-vous loggé?  
L'utilisateur root est loggé  

5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 
Oui le container a accès a internet car quand je fais apt update il y a des updates qui se font. Le resolveur est 192.168.65.7  

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
L'adresse IP est 172.17.0.2  
 
2.  Votre container a-t'il des **ports** ouverts?  
Non aucun port n'est ouvert.

### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
Le serveur utilise le port 80 en tcp.  
<img width="1510" height="100" alt="image" src="https://github.com/user-attachments/assets/fdf2f0f9-3b33-4abe-88fa-f89574da0381" />  
Apres avoir fait la commande `docker run -p80:80 --name mon-serveur-web nginx` le port de la machine est lié au port du conteneur. Le serveur est bien accessible depuis mon ordinateur.  
<img width="1670" height="125" alt="image" src="https://github.com/user-attachments/assets/3d8c78e1-e9b7-4ce9-96fc-889c3cba26ee" />


## 3. Construire des images

### 3.1. Figer un container 
<img width="2396" height="529" alt="image" src="https://github.com/user-attachments/assets/6260ed28-d9c3-419d-b672-d6b58573789e" />


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python