# Architecture 

![architecture](https://cdn.discordapp.com/attachments/954412021162598410/957634790184595507/unknown.png)

Notre architecture consiste de deux choses : un backend et un frontend. 

Le frontend est le côté client du site web. Il est le vitrine du site web dans lequel l'utilisateur peut interagir aux éléments du site. Le frontend est composé de HTML, CSS, et Javascript, et son but est de prendre l'info des utilisateurs. Lorsqu'il reçoit des données de l'utilisateur, il envoi ces données sur la forme des requêtes au backend.

Le backend est le côté serveur du site web. Il n'est pas accessible aux utilisateurs car il héberge et gère les informations qu'il reçoit. La partie API gère les requêtes HTTP appelées par l'user - qui demandent de récuperer des données spécifiques au système fichier (HTML, CSS, ou des images) ou la base des données. Ces requêtes peuvent être autorisées ou pas, et le backend envoiera une réponse au frontend, qui l'affiche à l'utilisateur.

# Backend

**Node.js**

Node.js est un server-side framework mise en place au Javascript Engine de Google Chrome. Développé par Ryan Dahl en 2009, il a été créé pour le développement rapide et évolutif des applications web. Il utilise une architecture I/O orienté aux événements, adapté pour les applications web qui consomment beaucoup de données. Écrit en Javascript, il peut être lancé sur Windows, Mac OS X, et Linux, et il a une bibliothèque extensive des modules qui simplifie le développement.

1. Justification du choix 

Pour notre backend, il y a quelques technologies qui seront agréable pour notre projet. Entre ces technologies, nous avons decidé d'implémenter Node.js. Django est facile à apprendre, mais il n'est pas adapté pour la création d'un API, qui est essentiel pour ce projet. Ruby on Rails est fondé sur une autre langue (Ruby), donc il nécessite une periode d'apprentissage, et il n'a pas assez de documentation. Aussi, il est lente et n'est pas trés évolutif. Laravel est une technologie open-sources qui porte du support et documentation extensive. Cependant, il faut une certaine maîtrise sue l'utilisation de PHP afin d'implementer la technologie. Pour ces tels raisons, nous avons choisi Node.js. 

Node.js est excellent pour la création d'un API, et également à la gestion responsive des requêtes. Deuxièmement, il est trés performant pour des sites web qui ne nécessitent pas trop de memoire. Finalement, Node.js a un support extensive grâce aux librairies, et il est customisable en utilisant un gestionnaire des packages (npm).

| Technologie    | Laravel [1]                                                                                                                                                     | Node.js [1]                                                                                                                                                                                           | Ruby on Rails                                                               | Django [6]                                                                                                       |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Langage        | PHP                                                                                                                                                         | Javascript                                                                                                                                                                                            | Ruby                                                                        | Python                                                                                                           |
| Architecture   | MVC [6]                                                                                                                                                        | Orienté événement [6]                                                                                                                                                                                 | MVC [5][8]                                                                  | MVT [6]                                                                                                          |
| Avantages      | - simple - documentation extensive car open-source - évolutif - fléxible à cause d'architecture MVC - modulable - intégration facile de logic dans le site web | - haute performance - customisation extensive grâce au gestionnaire de package (npm) - support exhaustive avec les librairies - excellent pour la création de l'API - gestion responsive des requêtes | - Efficace - Développement rapide - Excellent pour les grosses applications | - Facile à apprendre - Collaboration avec des bases des données relationnels - Évolutif - Documentation détaillé |
| Inconveniences | - manque des outils intégrés - besoin d'importation des outils third-party pour customiser le site web                                                         | - programmation asynchrone - un seul thread, incompatibles avec des outils qui ont besoin des CPU intensives                                                                                                                    | - Pas assez de documentation - Lente [8] - Pas trés évolutif                 | - Monolithique - Ne pas performant avec des petites applications - Difficile à implémenter                       |

2. Organisation du code
```
Dev-Web-2022/
├─ backend/
│  ├─ index.js
├─ frontend/
│  ├─ src/
│  │  ├─ index.css
│  │  ├─ index.js
│  ├─ public/
│  │  ├─ favicon.ico
│  │  ├─ index.html
├─ node_modules/
├─ package.json
```
### Explication
* Le dossier `node_modules` contient tous les modules que nous utilisons dans Node.js.
* Le fichier `package.json` permet de référencer le nom, la version, ainsi qu'une description du projet. Il permet également de créer des scripts que l'on peut ensuite appeler via la commande "npm" mais aussi de lister tout les packages installer dans NodeJS.
* Le dossier `backend` qui sert à contenir les fichiers backend du site web. Il contient le fichier `server.js` qui sert à démarrer le server web grâce au module Express et ce via la commande "node backend/index.js". 
* Finalement, nous retrouvons un dossier `frontend` qui contient lui-même deux sous-dossier, le premier appeler `src` qui stock tout les fichiers Javascript et CSS que nous avons besoin pour le site web et le second appeler `public` qui lui stock toutes les images et icons.

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/GabrielleCruz99Official/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : [Technologie choisie]

1. Justification du choix 

**MariaDB**

Pour notre base de données, nous avons comparé quatres logiciels populaires au tableau en-dessous. Entre ces logiciels, c'est un choix entre PostgreSQL et MariaDB grâce à leur niveau de sécurité et performance en comparant avec MySQL. MongoDB n'est pas un mauvais choix ; cependant, il n'est pas adapté pour la transaction des données. PostgreSQL et MariaDB sont open-source, donc leurs logiciels sont gratuits et portent des supports extensifs, et ils ont chacun leurs mérits. Nous avons choisi MariaDB car la documentation est plus accessible que PostgreSQL, qui n'en a qu'en anglais. Aussi, l'implémentation et entretien de database MariaDB est plus facile que PostgreSQL. Finalement, la gestion des requêtes et données est plus performant sur MariaDB.

| Technologie   | MariaDB                                                                                                                                                                                                         | MongoDB                                                                                                                                                                                  | MySQL [17]                                                                                                                                                                            | PostgreSQL [18]                                                                                                                                                                                                 |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Modèle        | Rélationel                                                                                                                                                                                                      | Non-rélationel / document store                                                                                                                                                          | Rélationel                                                                                                                                                                            | Object-relational                                                                                                                                                                                               |
| Avantages     | - haute performance - sécurité - facile à utiliser - support XML - license GPL/BSD, donc gratuit - meilleur execution des requêtes | - partition Shard pour l'organization des documents - basé sur Javascript - response plus réactif car orienté au document - simple - évolutif - gestion des données grâce à "map reduce" | - simple à implémenter - évolutif et fléxible - open-source et gratuit - développement rapide - haute sécurité                                                                        | - fiable - intégrité des données - multiprocessus - plusieurs modes de cryptage - supporte le type JSON pour les données - mises à jour de sécurité régulières - plus performant grâce à l'indexation partielle |
| Inconvenients | - moteur assez nouveau, pas de garantie pour les améliorations - besoin d'abonnement pour plus de support techniques - ne pas totalement compatible avec SQL                                                    | - incompatible avec SQL - pas de gestion de cache - non adapté pour le transaction des données                                                                                           | - non adapté pour les modèles plus complex - susceptible à la corruption des données - manque d'outils fiables pour le debugging - beaucoup de restraints à cause d'entreprise Oracle | - documentation extensive seulement en anglais - basse performance pour lire les données - pas disponible au tous les hôtes par défaut - difficile à implémenter                                                |

2. Diagrammes
![Schéma EA de la DB](https://user-images.githubusercontent.com/47248597/160298599-aa6fc3de-b548-4eda-9d37-61b13b61cb80.png)
![Schéma Relationnel de la DB](https://cdn.discordapp.com/attachments/954411494693560410/957637502330613780/unknown.png)

Nous avons réfléchi et décidé d'implémenter cinq entités dans notre base de données.

* `User` - contient les informations concernant les utilisateurs
* `Address` - contient les informations concernant l'adresse d'un utilisateur
* `Order` - contient les informations concernant la commande d'un utilisateur et les produits qu'ils ont achetés
* `Subscription` - contient les informations concernant l'abonnement d'un utilisateur, son durée, et ses dates de début et fin
* `Products` - contient les informations concernant les produits vendus dans le magasin du site web

# Frontend 

**React (ou ReactJS)**

1. Justification du choix du framework JS

Concernant le frontend de notre projet nous avons décidé d'utiliser la librairie React. Nous avons tout d'abord réduit nos choix entre les 3 technologies frontend les plus utilisées comme noté plus bas. Le choix devait donc se faire entre Vue, Angular ou React. Nous avons tout d'abord éliminé assez rapidement Angular car bien que ce framework soit très répandu et qu'il ait largement fait ses preuves, l'apprentissage est long et plus fastidieux que les deux autres et le framework est beaucoup plus lourd que ses compétiteurs ce qui le rend utile sur des projets de plus grande complexité que le nôtre. Ensuite nous avons du choisir entre Vue et React. Vue est assez récent et bien qu'il soit simple à apprendre et le plus léger des 3, il manque un petit peu de documentation et il est moins répandu que React ce qui rend la recherche plus fastidieuse en cas de pépin. Pour conclure, nous avons choisi React pour sa bonne documentation, sa facilité d'apprentissage mais aussi pour son efficacité dans le rendu grâce a la DOM virtuelle. Ayant la plus grande part de marché, React est très intéressant à apprendre et très efficace pour les projets de l'ampleur du notre.

| Technologie   | Vue JS                                                                                                                                                                                                         | Angular                                                                                                                                                                                  | React                                                                                                                                                                            |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Avantages     | - Très léger donc bonnes performances, grâce notamment à la DOM virtuelle.    - Communauté petite mais très active - Gain en popularité.   - Efficace pour des projets de plus petite ampleur.    - User friendly, ne requiert pas la connaissance du typescript. Apprentissage rapide.   | - Développée par Google.    - Basée sur typescript donc propre.  -	Grande communauté.  -	Synchronisation des données automatique dans l’architecture.   -	Package très complet, contient tous les outils nécessaire au développement d’applications. |   -  Développée par Facebook.   -	Virtual DOM, chaque changement passe d’abord par la DOM virtuelle et ne change pas la vraie DOM, donc léger et performant dans le rendu.   -	Très populaire donc bonne documentation et très grande communauté, pratique en cas de questions/doutes.   -  Apprentissage rapide, user friendly.   - La plus grande part de marché donc très intéressant de savoir l’utiliser.   -	Fonctionne bien avec d’autres librairies et donc offre un large choix d’outils à utiliser en parallèle. |
| Inconvénients   | -	Relativement récent donc documentation un petit peu légère. -	La communauté est plus petite et donc il est moins simple de trouver des infos ou de l’aide.  - Étant assez récente et légère, Vue est moins adaptée pour des projets de plus grande complexité.| -	Performances moindres car Utilisation de la Dom réelle et non virtuelle. Cela rend plus compliqué le debuggage.  - Très lourd et donc pas adapté pour des applications légères.  - Apprentissage plus difficile à cause notamment du TypeScript, plus chronophage que les autres.| -	Offre moins de fonctionnalités qu’Angular et a donc besoin de support d’autres librairies. |


2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code
```
Dev-Web-2022/
├─ backend/
│  ├─ index.js
├─ frontend/
│  ├─ src/
│  │  ├─ Components/
│  │  │  ├─ component1.js
│  │  │  ├─ component2.js
│  │  ├─  Styles/
│  │  │  ├─ component1.css
│  │  │  ├─ component2.css
│  │  ├─ App.css
│  │  ├─ App.js
│  │  ├─ index.css
│  │  ├─ index.js
│  ├─ public/
│  │  ├─ favicon.ico
│  │  ├─ index.html
├─ node_modules/
├─ package.json
```
[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]