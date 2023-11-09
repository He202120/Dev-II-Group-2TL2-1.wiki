Bonjour ceci est le diagramme UML de notre projet.

## Diagramme UML

![image](https://github.com/He202120/Dev-II-Group-2TL2-1/assets/92528729/073ded69-ec57-45bd-8ce8-ac7a663e7b38)

Nous avons choisi de séparer les différentes données qui regroupaient une enquête en différentes classes, tout d'abord nous avons créé une classe générale "Personne" qui va nous servi a instencier une personne. Nous avons ensuite créé une classe "Suspect" et "Enqueteur" qui sont toutes les deux des classes héritière de la classe "Personne" car l'utilisation d'une classe "Personne" nous évite de devoir créer un profil pour les deux classes (Enqueteur et Suspect). Une classe "Date" a elle aussi été crée pour simplifier l'encodage des dates pour la classe "Personne" et "entityEnq" ( qui représent l'enquête le lien entre ces classes est un lien de composition. Pour ce qui est de la classe "entityEnq" elle est reliée à un enqueteur par un lien d'association car un enqueteur peut avoir plusieurs enquêtes et inversement. Nous avons aussi créé une classe "Lieu" qui est relié à "entityEnq" par un lien de composition étant donné que qu'un lieu ne peut pas exister sans une enquête.

## Schéma architecture

![Capture d'écran 2023-11-09 133406](https://github.com/He202120/Dev-II-Group-2TL2-1/assets/92528653/676a77e6-138f-4b88-acd9-2760b2a77ff8)
