# Qualité du code

[Explication des conventions de codage, description des outils de "linting" et de tout ce qui a été mis en place pour s'assurer de la qualité du code produit.]

Au niveau des conventions de codage, pour le JS nous avons mis en place le CamelCase Upper. 
Le camelCase est une méthode de codage et d’écriture dans laquelle on utilise une initiale en majuscule pour les mots devant avoir un espace. Il a une certaine utilité et dans du JS il permet de mieux référencer une page auprès des moteurs de recherche comme google bing Yahoo, …  Cette technique est utilisée par Les SEO pour mieux référencer une page web naturellement c’est-à-dire sans payer le moteur de recherche.

Un exemple Simple de CamelCase en JS est une variable qui se nomme Cours d’anglais. On va la renommer en CoursAnglais. (Dans ce cas particulier on fait tomber le déterminant.) et dans le cas du HTML l’espace est remplacé par un tiret (-) par exemple : premier identifiant sera premier-identifiant.

Au Niveau de la documentation pour qu’un code soit considéré comme validé il faut que chaque fonction comporte au moins une documentation qui reprends une explication paramètre d’entrée et paramètre de sortie 
Par exemple 
```
/*JS DOC : la fonction est une fonction qui multiplie le paramètre a par le paramètre B et affiche le résultat en console puis le renvoi 
Input : 
{param} le premier nombre de la multiplication. 
{param} le second nombre de la multiplication. 
Output
@return le résultat de la multiplication

*/
```
Pour les review : ils doivent être fait le plus souvent possible et au minimum avant un merge ou que quelqu’un d’autre se retrouve sur la branche. Par exemple Gabriel et moi travaillons sur une même branche on va faire des review. Pour le moment cette fonctionnalité n’est pas encore automatiquement implémentée.


# Bilan global de la réalisation

## Historique des fonctionnalités

[Descriptions des fonctionnalités réalisées aux différentes étapes du projet (ex : MVP, sprint 1, ...), type "release notes"]

## Historique de conception

[Explications de l'évolution éventuelle des choix de conception au cours du projet.  Par ex : Changement d'architecture, modification de certains choix technologiques, refactoring approfondi, ... ]

## Bugs résiduels / dette technique

[Description des éventuels "éléments défecteux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées.]

# Bilan des implémentations individuelles d'US

## Bilan [Gabrielle Cruz]

[[US 05]](https://github.com/GabrielleCruz99Official/Dev-Web-2022/wiki/US05:-En-tant-qu%E2%80%99utilisateur,-j%E2%80%99aimerais-pouvoir-avoir-acc%C3%A8s-%C3%A0-une-page-de-commande-de-mon-panier-afin-de-proc%C3%A9der-%C3%A0-l%E2%80%99achat-du-service-choisi.)

Simply put, this User Story has progressed slowly due to the massive delay we have in other parts of the project. I have set up the page itself, and it is linked to other parts of our website using React Router. I am currently working on making it appear similar to the mock-ups I created back then. However, this page is not yet dynamic since the backend has not been fully implemented.

If I were to progress more into my personal User Story, I would need something of a miracle to ease my responsibilities from other parts of the project. It's because I feel like I need to do everything that should and must be completed, and I feel overwhelmed. I'm not sure how to progress through this project properly. Even though creating the frontend side of the page isn't difficult (given my growing experience in the internship), it's difficult to manage this at the same time as the more important tasks, such as completing the backend and linking the database.

## Bilan [Matthew Everard]

[[US 07]](https://github.com/GabrielleCruz99Official/Dev-Web-2022/wiki/US-07:-En-tant-qu%E2%80%99utilisateur,j%E2%80%99aimerais-avoir-acc%C3%A8s-%C3%A0-une-page-de-paiement-afin-de-payer-le-service-auquel-je-souscris)

Dans le cadre de mon US perso : 
J’ai avancé dans la création d’une branche mais pas encore mis en place un système de contrôle avec des review. Pour le moment aucun merge n’a été créé. La page de paiement front end ainsi que son Js est celle de reprise dans une des nombreuses documentations de stripe. Pour le back end j’ai rajouté les fonctions de stripe pour communiquer mais pas encore mis en place les routes. Je dois encore effectuer plus de recherche pour comprendre comment fonctionne cette plateforme avec notre backend car j’ai trouvé beaucoup de tuto mais soit en PHP ou avec Wordpress. Et le peu de tuto en Node m’ont permis d’avancer mais je n’ai pas compris le fonctionnement du processus. Lors d’un paiement. Le compte sur le site Stripe est déjà créer et nous avons déjà les clés privé et public. Pour avancer je dois encore créer un front end personnaliser à sensoria. 