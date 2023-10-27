# Cahier des charges 
Charlier Martin<br>
Ciamala Kombe Greg Mukendi<br>
Zanmo Kenfack Wilfried   
26 octobre 2023

***

## Description du client
Mr Martin Dupond travaille dans la police depuis plus de 15 ans, il s'occupe plus particulièrement des enquêtes criminelles. Il se charge de résoudre les enquêtes et d'enregistrer toutes les informations qui les concerne.

***

## Présentation du Projet et de la problématique
L'enqueteur Dupond s'est retrouvé submerger d'une quantité conséquente de documents d'enquêtes. Il est donc très difficile d'organiser et de retrouver les éléments d'une enquête dont il aurait besoin, ce qui lui coûte énormement de temps qui pourrait être utiliser dans d'autres activités.

Mr Dupond souhaiterait disposer d'un outil lui facilitant la gestion d'enquêtes, leurs encodages, leurs informations,... le tout pour reduire la quantité de documents papier.

***

## Objectif du client
Dans le cadre de son travail et pour gagner d'avantage de temps à consacrer à d'autres activités, Mr.Dupond apprécierai être en possession d'un produit de gestion spécialisé dans le travail d'enquêteur; un logiciel permettant d'enregistrer, analyser, modifier et effacer les enquêtes ainsi que toutes ces informations et éléments. Nous parlons ici d'un logiciel offrant la capacité de se renseigné sur n'importe quelle enquête en très peu de temps.

De plus, le logiciel devra être utilisable par la totalité du corps de police chargé des enquêtes et devra donc respecter certaines norme d'ergonomie, notamment avec l'interface.

## Les intervenants
Du coté client nous avons Mme Durand qui est une développeuse web full stack s'occupant de la maintenance de plusieurs sites se trouvant sur des hebergeurs différents. Le prestataire est M.Charlier développeur en freelance depuis 5ans, il a l'habitude de travailler en python et s'occupe de maintenance serveur depuis 2ans. Il s'occupera de la partie développement en ce qui concerne la partie maintenance la cliente a précisé qu'elle pouvait s'en charger.

## Les utilisateurs et public cible
Le programme sera exploité par Mme Durand dans la gestion de maintenance des sites web de ses clients. Il y aura aussi des avantages pour les clients qui auront de meilleures temps de réactions en ce qui concerne la gestion d'erreurs pour leurs sites web.

## Planification et organisation
Les intervenants se sont accordés sur une réunion de feedback toutes les deux semaines, le projet devra être réalisé pour la seconde moitié de décembre. La présentation sera réalisée par M.Charlier pour Mme.Durand qui pourra évaluer l'avancée du projet et si il y a des modifications a faire.

En ce qui concerne le MVP il regroupera les fonctionnalités de base comme le dashboard avec l'indicateur de performances et la détection des erreurs. Mme Durand devra validé l'adéquation des services sur base du prototype du point de vue fonctionnel.

## Demandes fonctionnelles

### Objectifs principaux
La cliente souhaite un logiciel développé en python lui permettant de centraliser les différents sites de ses clients. Ils devront être regroupé sur un dashboard avec des indicateurs de performances comme un indicateur sur l'état des sites avec par exemple:
* La joignabilité 
* Les perfomances sont-elles suffisantes
* L'état de fonctionnement

### La Gestion des erreurs
Le logiciel devra aussi être capable de fournir des indices sur ce qui pose problème avec par exemple un indicateur de performance qui pourrait fournir les délais ou temps de chargement de la page. Il devra aussi être capable de diagnostiquer si il s'agit d'une erreur dans le code du site avec par exemple une [Error 500](https://developer.mozilla.org/fr/docs/Web/HTTP/Status/500) en http, une erreur du coté serveur ou encore une erreur au niveau de la connectivité ip.

### Une interface en ligne de commande
Pour plus de précision le logiciel doit être capable d'investiguer sur un site en particulier pour une meilleure prise en main de la part de la cliente, l'interface sera réalisé en ligne de commande. Il devra être capable de fournir des informations sur un site en particulier tel que:
* Les ports ouverts
* Le temps de chargement de la page d'accueil du site

### Prise en charge de la diversité des sites
Etant donné que la client travaille avec plusieurs types de sites web comme:
* Des sites statique
* Des CMS
* Des sites dynamiques sur-mesure

Le logiciel devra être capable de s'adapter à cette diversité et ainsi fournir les outils adéquats en fonction du type de site analysé. La cliente doit être capable de configurer site par site les tests à appliquer.

### Système de notification
La cliente souhaite avoir la possibilité de recevoir des notifications sous forme SMS pour les erreurs urgentes ou sous format mail pour les moins urgentes. Cependant,  il devra être paramètrable comme par exemple pour les week-ends, les soirées ou encore les vacances.

### Gestion de la maintenance 
La cliente souhaite prendre en main la maintenance si le logiciel est bien développé en python.

## Le coût du projet 
Estimation du temps de travail: 300 heures
tarif par heure: 25€/h