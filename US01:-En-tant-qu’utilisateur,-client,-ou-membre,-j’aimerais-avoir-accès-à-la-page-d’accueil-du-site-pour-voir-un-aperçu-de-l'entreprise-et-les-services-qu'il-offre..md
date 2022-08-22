# Description, intérêt et objectif

Cette User Story consiste de l'affichage de l'aperçu du site web Sensoria. L'intérèt de cette US est de montrer les services essentielles et l'introduction du site vers les utilisateurs, clients, et membres qui accédent le site web. L'objectif de ce site est d'établir une page de garde ou index du site Sensoria où les utilisateurs du site peuvent accédes les services en offre.

# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Lorsqu'un utilisateur, client, ou membre accéde le site, il peut voir une aperçu de la service Sensoria.
* Lorsqu'un utilisateur, client, ou membre accéde le site, il peut voir une barre de navigation pour accéder les differents services du site, comme la page de vente.
* Lorsqu'un utilisateur accéde le site, il peut voir un lien vers la page d'inscription ou connexion dans la barre de navigation.
* Lorsqu'un client ou membre accéde le site, il peut voir un lien vers leur propre page de profile.

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* [ ] Le client a testé lui-même la US et l'a validée
* [x] Au moins un autre développeur a fait une "review de code"
* [ ] Le code de la US est déployé sur la branche production
* [ ] La documentation de la US est réalisée


# Apparence / Layout

## Emplacement

En cours de développement, nous pouvons accéder la page d'index du site Sensoria ici: `http://localhost:3000/`.

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

## Screenshots

### Screenshot de la page de garde pour les utilisateurs non connectés

![SS de la page de garde pour le client ou membre](https://user-images.githubusercontent.com/47248597/185903825-20633330-2f26-4606-9c4c-71135ff0a391.png)

### Screenshot de la page de garde pour les clients ou membres

![SS de la page de garde pour un utilisateur non connecté](https://user-images.githubusercontent.com/47248597/185903912-461ffe4d-649d-4deb-9a5f-e6974ea97bd0.png)


# Dépendances techniques

## Prérequis



## Utilisation de l'API

* `GET /sessions` - nous allons voir si le client ou le membre du site a un token valid pour accéder tous les services du site.

## Librairies

* Bootstrap

## Impact sur la DB

Il n'y a aucun impact direct sur la DB.

# Découpage en tâches

* [x] - Créer la base de la page d'index
* [x] - Ajouter la navigation
* [x] - établir le routage dans le front-end
* [ ] -  Détailler l'introduction et l'aperçu du site Sensoria

+ Estimation du temps de réalisation: `1-2 heures`

