# Architecture 

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

# Backend

**Node.js**

1. Justification du choix 

| Technologie    | Laravel                                                                                                                                                        | Node.js                                                                                                                                                                                               | Ruby on Rails                                                               | Django                                                                                                           |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Langage        | PHP                                                                                                                                                            | Javascript                                                                                                                                                                                            | Ruby                                                                        | Python                                                                                                           |
| Architecture   | MVC                                                                                                                                                            | Orienté événement                                                                                                                                                                                     | MVC                                                                         | MVT                                                                                                              |
| Avantages      | - simple - documentation extensive car open-source - évolutif - fléxible à cause d'architecture MVC - modulable - intégration facile de logic dans le site web | - haute performance - customisation extensive grâce au gestionnaire de package (npm) - support exhaustive avec les librairies - excellent pour la création de l'API - gestion responsive des requêtes | - Efficace - Développement rapide - Excellent pour les grosses applications | - Facile à apprendre - Collaboration avec des bases des données relationnels - Évolutif - Documentation détaillé |
| Inconveniences | - manque des outils intégrés - besoin d'importation des outils third-party pour customiser le site web                                                         | - programmation asynchrone - un seul thread, incompatibles avec des CPU intensives                                                                                                                    | - Pas assez de documentation - Lente - Pas trés évolutif                    | - Monolithique - Ne pas performant avec des petites applications - Difficile à implémenter                       |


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