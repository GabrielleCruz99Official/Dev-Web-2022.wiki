## US 15: En tant qu’administrateur, j’aimerais avoir accès a une page reprenant toutes les commandes des clients/utilisateurs afin de pouvoir procéder à la préparation des commandes.

# Description, intérêt et objectif

Us perso
Auteur : Loïc Pouplier

Tout d'abord cette user story n'est utilisée que par l'utilisateur commerçant (le propriétaire du site). Cette page est d'abord divisée en deux catégories, les commandes traitées et non traitées. Elle se présente sous la forme d'un tableau contenant les numéros de commandes, le contenu de la commande, les informations du client ayant fait la commande, le montant versé par le client et enfin un petit bouton permettant de changer l'état d'une commande de "non traitée" à "traitée".


# Critères d'acceptation

- L'administrateur (commerçant) a directement accès au tableau reprenant les dernières commandes passées. 
- Les commandes changent bien d'état après une pression sur le bouton "traitée".

## Validations fonctionnelles spécifiques à la US

- L'administrateur (commerçant) a directement accès au tableau reprenant les dernières commandes passées. 
- Les commandes changent bien d'état après une pression sur le bouton "traitée".

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement
Une fois connecté en tant qu'administrateur du site j'ai accès à la page de commandes depuis la page d'accueil via un menu déroulant.

## Maquettes

![](https://cdn.discordapp.com/attachments/850465165661044787/955264618664693790/us2.png)

# Dépendances techniques

## Prérequis

le Backend et la DB doivent etre en place ainsi que le frontend. Les pages de connexion, de commandes, de paiement doivent tourner afin que des commandes puissent être effectuées et ainsi atterrir sur cette page-ci

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

React

## Impact sur la DB

Utilisation de la DB en lecture pour afficher les données des commandes et en écriture pour pouvoir changer l'état traité ou non traité de la commande.

# Découpage en tâches

-créer le frontend de la page avec un tableau.
- aller chercher les données dans la DB via le backend

+ Estimation du temps de réalisation

environ 2h30

