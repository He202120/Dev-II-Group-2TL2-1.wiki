Bonjour ceci est le diagramme UML de notre projet.

## Diagramme UML

![image](https://github.com/He202120/Dev-II-Group-2TL2-1/assets/92528729/073ded69-ec57-45bd-8ce8-ac7a663e7b38)

Nous avons choisi de séparer les différentes données d'une enquête en plusieurs classes, tout d'abord nous avons créé une classe générique "Personne" qui va nous servi a instencier une personne avec des informations comme nom,prenom,dateNaissance,etc. La classe "Date" va nous servir à générer des dates pour un personne ou pour une enquete (le lien entre ces classes est un lien de composition). Nous avons ensuite créé une classe "Suspect" et "Enqueteur" qui sont toutes les deux des classes héritière de la classe "Personne" car l'utilisation d'une classe "Personne" nous évite de devoir créer un profil pour les deux classes (Enqueteur et Suspect). 
  
Pour la classe "Enqueteur" nous avons juste rajouter un matricule pour chaque enqueteur. Et pour la classe "Suspect" nous avons volontairement ajouter un id, un numéro de téléphone (nous ne l'avons pas mit dans la classe "Persone" car nous ne voulions pas qu'un enqueteur possède un numéro de téléphone) et un alibi (qui nous permettra de supposer qui sont les coupables parmis les suspects. Pour ce qui est de la classe "Enquete", elle est reliée à un enqueteur par un lien d'association car un enqueteur peut avoir plusieurs enquêtes et inversement, elle possède aussi un lien associatif vers la classe "Suspect" car une enquête possède un ou plusieurs suspects. Nous avons aussi créé une classe "Lieu" qui est relié à la classe "Enquete" par un lien de composition étant donné que qu'un lieu n'a pas à exister en-dehors d'une enquête, elle possède aussi un lien d'association avec les classes "Suspect" et "Preuve" car un suspect habite à un lieu et une preuve à été retrouvée à un lieu. Pour la classe "Preuve" nous avons un lien d'aggrégation avec la table "Enquete" et "Suspect" car les preuves peuvent exister en-dehors des Enquetes.
  



## Schéma architecture

![Capture d'écran 2023-11-09 133406](https://github.com/He202120/Dev-II-Group-2TL2-1/assets/92528653/676a77e6-138f-4b88-acd9-2760b2a77ff8)

Ce schéma structure en détails les éléments essentiels qui seront utilisé pour implémenter la solution final. Il est séparé en 3 groupes distinct correspondant chacun à infrastructure importante: le **réseau interne** de la police, l'**internet** et les différentes **APIs** utilisées.

Le réseau interne regroupera une grande majorité des éléments nécessaire aux projets; l'on parle ici du _logiciel intégré à chaque ordinateur_ correspondant ainsi qu'_une base de données interne_ possédant les informations des enquêtes, des témoins, des suspects, des lieus, etc. L'application devra être en mesure de **demander des requêtes** à cette base de donnée et **recevoir des informations à afficher** sur les postes utilisateurs.

Pour pouvoir accéder aux APIs (google maps, gouvernement,...), une _connexion internet est nécessaire_ se qui oblige un passage sur ce dernier. Les APIs sont elles mêmes relié à des bases de données regroupant des informations sur divers sujets pouvant être utilisé dans notre projet, ces dernières pourront nous aider à: construire des maps interactifs, obtenir les nationalités de tous les pays reconnus,...