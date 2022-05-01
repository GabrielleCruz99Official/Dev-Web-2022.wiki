# Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

### Introduction et explication: 
A quoi sert un test unitaire il sert tout d’abord à tester son code, car il va tester séparément chaque unité.
Cela va de détecter les erreurs locales et c’est pour cela qu’il est important que chaque unité soit testée. Afin de d’avoir un test complet et efficace.
Pour réaliser les différents tests sur ces unités, on y définit des valeurs d'entrée et de sortie du test et si les valeurs prévues ne sont pas les mêmes que celles qu'on reçoit l'erreur est détectée. 

Pour les test Frontend JS et backend JS nous allons utiliser _**Jest **_ qui nous permet de tester React et de créer des Mocks (cela va émuler des entrées de données) ou tout autre type d’objet comme un array,…. Attention les test unitaires peuvent laisser des erreurs.

Pour lutter à ceci nous allons implémenter un test d’intégration. Cela va permettre de détecté des erreur non reprise par les test unitaires. Ce type de test permet de vérifier la fonctionnalité du projet, ses performances ainsi que sa fiabilité. Dans notre cas nous allons utiliser **_Postman _**qui est reconnu pour les API. Car il peut afficher via une interface graphique les différents éléments de la requêtes.


Pour finir sur les test Il nous faut implémenter des test end2end pour tester l’ensemble du projet du début à la fin. Il va vérifier que l’expérience utilisateurs se déroule sans problème.
Pour se faire on va simuler des scenario utilisateur qui utilise le projet de différentes façon.

Dans notre cas nous allons utilisé _**Cypress**_.


## Tests unitaires : Bilan

[A indiquer : 
- le nombre de test, 
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
]

## Tests d'intégration : Bilan 

[Idem]


## Tests end-to-end : Bilan 

[Idem] 

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Etudiant 1

[Bilan personnel de la réalisation des tests de l'US implémentée. ]
[Lien vers le code de test produit par l'étudiant]
[Tableau de valeurs input/output utilisés pour chaque test]

