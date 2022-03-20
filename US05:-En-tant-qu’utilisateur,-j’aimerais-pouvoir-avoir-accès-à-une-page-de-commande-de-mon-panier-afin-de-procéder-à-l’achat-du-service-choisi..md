# Description, intérêt et objectif
US Perso

Auteur:  Gabrielle Cruz

Cette User Story consiste d'abord de l'affichage d'un rapport global du panier d'un utilisateur, qui montre les services et les produits choisis dans la page vente, et leurs prix. Le rapport restera pour la durée de la session d’utilisateur, et se videra après 5-10 minutes d’inactivité. L’utilisateur décrit dans cette User Story est soit un utilisateur normal, soit un utilisateur inscrit dans le site.

Deuxièmement, l’User Story consiste d’un formulaire qui consiste des champs pour les informations de contact (e.g. mail, numéro téléphone ou gsm) et l’adresse de l’utilisateur. Cette étape est nécessaire pour pouvoir contacter l’utilisateur lors de la livraison des produits. Cependant, ces informations sont privées, donc il faut respecter le règlement RGPD.

Finalement, l’User Story consiste en quelques boutons. Ces boutons peuvent : soit confirmer l’achat des produits et rediriger l’utilisateur vers le page de paiement, soit permettre à l'utilisateur de sortir de la page de commande.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* Lorsque l’utilisateur clique sur le bouton « Checkout » sous l’onglet du panier, il est redirigé vers la page de commande, où il trouve un rapport global de son panier, le formulaire de contact, et les boutons de confirmation et de retour.
* Lorsque l’utilisateur affiche le formulaire de contact dans le page de contact : 
    - Si l’utilisateur est connecté au site, le formulaire sera remplacé par une liste d'adresse, où l'utilisateur peut choisir l'adresse de facturation.
    - Si l'utilisateur n'est pas connecté au site, le formulaire sera vide et l’utilisateur doit remplir les champs par les informations de contact.
        + Si les informations remplies respectent le format demandé et ne constituent pas un doublon avec le DB, elles seront sauvegardées sur le profil d’utilisateur lors du paiement.
        + Si les informations ne sont pas conformes, un pop-up d’erreur s’affiche et invite l’utilisateur à corriger les informations en mettant en rouge les informations concernées.
* Lorsque l’utilisateur clique sur le bouton “Retour” sur le pied de la page de contact, l’utilisateur sera redirigé à la page de vente, en gardant les articles mis dans le panier.
* Lorsque l’utilisateur clique sur le bouton “Payer” sur le pied de la page de contact, l’utilisateur sera redirigé à la page de paiement, avec le sous-totale de son panier.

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
La page de commande ne sera accessible qu’en présence des articles dans le panier d’utilisateur. Quand un article est mis dans le panier, nous pouvons accéder la page lors d’un clic sur le bouton `checkout` dans le panier.

## Maquettes

### Maquette de page avec un user enregistré
![Maquette de page avec un user enregistré](https://cdn.discordapp.com/attachments/913185675073970249/955231029608738876/mockup_logged_in_user_with_address.png)

### Maquette de page avec un user non-enregistré
![Maquette de page avec un user non-enregistré](https://cdn.discordapp.com/attachments/913185675073970249/955232405122326648/mockup_non_user.png)

# Dépendances techniques

## Prérequis

* [ ] L'installation du frontend et du backend
* [ ] L'installation de database
* [ ] La création de la page de vente/produits et l'onglet du panier
* [ ] Une route dans l'API

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

+ Estimation du temps de réalisation

