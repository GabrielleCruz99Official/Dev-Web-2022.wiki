# Description, intérêt et objectif
US Perso

Auteur:  Gabrielle Cruz

Cette User Story consiste d'abord de l'affichage d'un rapport global du panier d'un utilisateur, client, ou membre, qui montre les services et les produits choisis dans la page vente, et leurs prix. Le rapport restera pour la durée de la session d’utilisateur, et se videra après 5-10 minutes d’inactivité. L’utilisateur décrit dans cette User Story est soit un utilisateur normal, soit un utilisateur inscrit dans le site. En plus, l’User Story consiste en quelques boutons. Ces boutons peuvent : soit confirmer l’achat des produits et rediriger l’utilisateur vers le page de paiement, soit permettre à l'utilisateur de sortir de la page de commande.

Il y a une condition essentielle pour avoir accéder la page du panier: si c'est un utilisateur qui accéde le page à partir de la page de magasin, il est rédirigé vers la page d'inscription pour créer une compte. Sinon, le client ou membre accéde la page comme attendu.


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Lorsqu'un utilisateur accéde la page panier, il est rédirigé vers la page d'inscription pour créer un compte.
* Lorsque le client ou membre clique sur le bouton « Checkout » sous l’onglet du panier, il est redirigé vers la page de commande, où il trouve un rapport global de son panier, et les boutons de confirmation et de retour.
* Lorsque le client ou membre clique sur le bouton “Retour” sur le pied de la page de contact, l’utilisateur sera redirigé à la page de vente, en gardant les articles mis dans le panier.
* Lorsque le client ou membre clique sur le bouton “Payer” sur le pied de la page de contact, l’utilisateur sera redirigé à la page de paiement, avec le sous-totale de son panier.

## Validations génériques

* [ ] Le client a testé lui-même la US et l'a validée
* [x] Au moins un autre développeur a fait une "review de code"
* [ ] Le code de la US est déployé sur la branche production
* [ ] La documentation de la US est réalisée

# Apparence / Layout

## Emplacement

La page de commande ne sera accessible qu’en présence des articles dans le panier d’utilisateur. Quand un article est mis dans le panier, nous pouvons accéder la page lors d’un clic sur le bouton `checkout` dans le panier.

## Maquettes

### Maquette de base de la page avec un panier rempli

![Maquette de page avec client ou membre](https://cdn.discordapp.com/attachments/950075756644532234/957705372301398066/mockup.png)

## Screenshots

### Screenshot de la page avec les fonctionnalités
![SS de page avec l'adresse du client ou membre](https://cdn.discordapp.com/attachments/913185675073970249/1011221678057070632/unknown.png)
# Dépendances techniques

## Prérequis

* [x] La page de magasin doit être établi et peut afficher les produits en vente
* [x] La base de données est installé et configuré.
* [x] Le route `/products` de l'API est créé, testé et validé.
* [x] Le route `/orders` de l'API est créé, testé et validé.
* [x] Le route `/users` de l'API est créé, testé et validé.
* [x] Le route `/address` de l'API est créé, testé et validé.


## Utilisation de l'API

* `POST /orders` - nous allons diriger l'utilisateur de son panier vers la page de paiement, la transformation du panier à une commande et la soumission vers la database en parallèle
* `GET /address/:id` - nous allons prendre l'adresse de l'utilisateur

## Librairies

Les librairies utilisées sont les suivantes:
* Bootstrap - pour faire le CSS

## Impact sur la DB

Cette User Story aura un impact sur le tableau `Order` de la base des données, car la commande est liée à l'utilisateur. 

# Découpage en tâches

- [x] Créer la page de base
- [x] Insérer la barre de navigation
- [x] Créer un section pour le rapport global de panier
- [x] Créer les deux boutons pour retourner ou confirmer la commande
- [x] Charger le panier et transformer comme une commande 
- [x] Établir un lien entre la page de panier et la page de vente
- [x] Établir un lien entre la page de panier et la page de paiement
- [x] Établir un lien entre la page de panier et la page d'inscription et connexion
+ Estimation du temps de réalisation: `5-6 heures`

