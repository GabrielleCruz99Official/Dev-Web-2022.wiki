

# Description, intérêt et objectif

Us perso Auteur : Everard Matthew

Cette Us concerne la fonction paiement du site web, elle sera utilisé par chaque
utilisateur enregistré qui confirme une commande. <br>
L'utilisateur clique sur un bouton payer, ensuite il est redirigé vers une page de paiement <br>
Cette page de paiement lui demande ses informations de paiement et lui demande de confirmer. <br>
Pour confirmer le client devra mettre ses informations de paiement valide la plateforme s'occupe de la vérification des informations. <br>

L'utilisateur recevra un "ticket de caisse" par mail qui sera envoyer par la plateforme de paiement. <br>
Le design la page est simpliste et ressemble à une facturation classique dans le commerce. <br>
Le code source de la page sera celle de la plateforme de paiement. <br>
le commerçant peut aller sur le site de la plateforme de paiement qui lui affiche l'historique des transactions quand il se connecte. <br>
Le commerçant peut vérifier si l'état du paiement. <br>
  




# Critères d'acceptation:

Une page de proposition de paiement s'affiche avec un bouton payer.
La page de confirmation s'affiche avec les infos récapitulatifs.
Le paiement est bien effectué.

# Validations fonctionnelles spécifiques à la US
* la page est bien généré par la plateforme de paiement.
* Le client à la possibilité de remplir les champs avec ses informations de paiement. 
* Le client peut confirmer son paiement en cliquant sur le bouton confirmer 
* Le client reçois une confirmation par mail de son paiement par la plateforme de paiement
* L'administrateur (commerçant) peut voir un historique des paiements sur le site de la plateforme de paiement en se connectant à un panel admin
* L'administrateur (commerçant) sait vérifier que le paiement à bien été effectué.

  


# Validation Génériques:

* Le client a testé lui-même la US et l'a validée <br>
* Au moins un autre développeur a fait une "review de code" <br>
* Le code de la US est déployé sur la branche production <br>
* La documentation de la US est réalisée <br>


# Apparence / Layout:

### Emplacement:
La page s'affiche après une confirmation de commande sur une nouvelle page HTML. <br>
Cette page est externe. <br>

## Contraintes:
Le client aimerait une plateforme de paiement externe de type Paypal ou Stripe.<br>
La maquette ci-dessous illustre Stripe <br>
Le client à une légère préférence sur Stripe  <br>

## Dépendances techniques.
Cette page à besoin d'un backend fonctionnel. <br>
Que le package NPM de la plateforme de paiement soit installé <br>
Que la plateforme de paiement soit relié et configuré au backend.<br>

## Impact Niveau de La DB.<br>
Quand le paiement est passé il modifie dans la base de données le champs booléen par un true.<br>

## L'API:
Le paiement sera géré par du JS (en backend). Mais une Api est disponible en backend afin de recevoir une confirmation pour la base de données qui changera le champ booléen. Notre API change seulement le champs booléen.


## Découpage en tache: 
* Il faut installer le pack NPM de la plateforme de paiement. 
* Coder en backend le script paiement.
* Relier le compte via un token dans le script.



### Maquette:
![exemple paiement ](https://raw.githubusercontent.com/GabrielleCruz99Official/Dev-Web-2022/main/maquette%20paiement.png)<br>
maquette disponible dans le main.

## Temps Estimé:
6H







 







 
 