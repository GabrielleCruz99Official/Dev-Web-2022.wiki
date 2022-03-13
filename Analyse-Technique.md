# Architecture 

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

# Backend

**Node.js**

1. Justification du choix 

Pour notre backend, il y a quelques technologies qui seront agréable pour notre projet, et nous avons decidé d'implémenter Node.js. Node.js est excellent pour la création d'un API, et également à la gestion responsive des requêtes. Deuxièmement, il est trés performant pour des sites web qui ne nécessitent pas trop de memoire. Finalement, Node.js a un support extensive grâce aux librairies, et il est customisable en utilisant un gestionnaire des packages (npm).

| Technologie    | Laravel [1]                                                                                                                                                     | Node.js [1]                                                                                                                                                                                           | Ruby on Rails                                                               | Django [6]                                                                                                       |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Langage        | PHP                                                                                                                                                         | Javascript                                                                                                                                                                                            | Ruby                                                                        | Python                                                                                                           |
| Architecture   | MVC [6]                                                                                                                                                        | Orienté événement [6]                                                                                                                                                                                 | MVC [5][8]                                                                  | MVT [6]                                                                                                          |
| Avantages      | - simple - documentation extensive car open-source - évolutif - fléxible à cause d'architecture MVC - modulable - intégration facile de logic dans le site web | - haute performance - customisation extensive grâce au gestionnaire de package (npm) - support exhaustive avec les librairies - excellent pour la création de l'API - gestion responsive des requêtes | - Efficace - Développement rapide - Excellent pour les grosses applications | - Facile à apprendre - Collaboration avec des bases des données relationnels - Évolutif - Documentation détaillé |
| Inconveniences | - manque des outils intégrés - besoin d'importation des outils third-party pour customiser le site web                                                         | - programmation asynchrone - un seul thread, incompatibles avec des outils qui ont besoin des CPU intensives                                                                                                                    | - Pas assez de documentation - Lente [8] - Pas trés évolutif                 | - Monolithique - Ne pas performant avec des petites applications - Difficile à implémenter                       |

2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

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

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

**[Technologie(s) choisie(s)]**

1. Justification du choix du framework JS

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]