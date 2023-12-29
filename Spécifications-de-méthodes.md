# Spécifications de Martin
##  Spécifications de la classe "[Personne](https://github.com/He202120/Dev-II-Group-2TL2-1/blob/main/Sp%C3%A9cification%20de%20la%20classe%20Personne.py)"
### Méthode 1 : set_age(self,date)
Modifie la date de naissance d'une personne qui se trouve dans les attributs Jour, Mois, Année interne à l'objet dateobj de classe Date.  
PRE: -   
POST: Modifie l'attribut dateobj qui est un objet de classe Date stocké dans l'objet courant par les paramètre de cette fonction jour_annif, mois_annif, annee_annif.  
RAISES: Renvoie une erreur ParamExceptionError si les attributs ne respectent pas les conditions ou que la date se trouve dans le futur.  
### Méthode 2 : get_age(self)
Calcule l'âge de la personne en utilisant la date actuelle et sa date de naissance.  
PRE: Aucun  
POST: Renvoie un entier représentant l'âge de la personne calculé en années en utilisant les attributs Jour, Mois, Année et dateactuel stocké dans l'objet dateobj  
RAISES: Renvoie une erreur ValueError si la date de naissance de la personne est dans le futur.
## Spécifications de la classe ["lieu"](https://github.com/He202120/Dev-II-Group-2TL2-1/blob/main/Sp%C3%A9cifications%20de%20la%20classe%20Lieu.py)   
### Méthode 3 : creer_map(self)
Crée une carte du monde se focalisant sur les attributs latitude et la longitude stocké dans l'objet courant pour stocker la carte dans un fichier html.  
PRE: -  
POST: Va creer un fichier portant l'id de l'objet courant et y stocker la carte.html.  
RAISES: Renvoie une erreur NoLatLongError si l'objet courant ne possède pas de valeurs pour les attributs latitude et longitude. 
###  Méthode 4 : lat_long(self,nom_ville, nom_rue, numero_maison)
Va modifier les attributs latitude et la longitude d'un endroit grâce aux attributs nom de la ville, le nom de la rue, et le numéro de maison qui sont stocké dans l'objet courant.  
PRE: lors de l'initialisation, les attributs nom ville, nom rue et numero_maison doivent être correctement orthographiés et existés.  
POST: Modifie l'objet courant pour y ajouter la latitude et la longitude d'un lieu dans leurs attributs respectifs.  
RAISES: Renvoie une erreur ParamExceptionError si il y a une erreur dans les paramètres ou si aucun lieu n'a été trouvé.
## Spécification de la classe ["Personne"](https://github.com/He202120/Dev-II-Group-2TL2-1/blob/main/Sp%C3%A9cification%20de%20la%20classe%20Personne.py)
### Méthode 5 : is_meme_addresse(self,autre)
Prends l'objet courant et un autre objet de la classe Personne nous dit si les enquetes se trouvent dans la même ville  
PRE: -  
POST: va surcharger l'opérateur == de la classe personne et va nous renvoyer True si les personnes sont dans la même ville sinon False   
RAISES: Renvoie une erreur ParamExceptionError si autre n'est pas un objet de la classe Enquete.   
# Spécifications de Wilfried
## Spécifications de la classe "[Preuve](https://github.com/He202120/Dev-II-Group-2TL2-1/blob/main/Sp%C3%A9cification%20de%20la%20classe%20Preuve.py)"
### Méthode 1 : contexte(self)  
Contient des informations permettant de spécifier les détails selon lesquels la preuve a été collectée.   
PRE : -  
POST : Renvoie les informations enregistrées pour comprendre l'importance de la preuve dans le cadre de l'enquête.     
### Méthode 2 : preuve_notes(self)   
Contient les remarques, observations ou détails supplémentaires pertinents à la preuve.  
PRE : -  
POST : Renvoie des informations complémentaires si nécessaire dans le cadre de l'enquête.       
### Méthode 3 : Type_de_preuve(self)    
Permet de sélectionner le type de preuve parmi une liste de types prédéfinis (document, témoignage, élément physique, etc.).  
PRE : -  
POST : Renvoie un type précis de preuve pour faciliter l'avancement de l'enquête.      
###  Méthode 4 :Source_preuve(self)    
indique la personne, l'endroit ou l'entité qui a fourni ou généré la preuve.  
PRE : -  
POST : Enregistre la preuve afin d'assurer la traçabilité de la preuve.        
### Méthode 5 : Liens_preuve(self)    
inclure des références ou des liens valides vers d'autres données ou sources liées à la preuve.  
PRE : -  
POST : Fournit des éléments de référence et des informations supplémentaires pertinentes liées à la preuve     

# Spécifications de Greg
## Spécifications de la classe "[Enquete](https://github.com/He202120/Dev-II-Group-2TL2-1/blob/main/Sp%C3%A9cification%20de%20la%20classe%20Enquete.py)"
### Méthode 1 : pourcentage_coupable_suspect(self)  
Va calculer en fonction des alibis et des informations sur l'enquete le pourcentage de chance qu'un suspect soit coupable   
PRE: -   
POST: renvoie une liste composée des suspectes et du pourcentage de chance qu'il soit coupable   
### Méthode 2 : type_infraction(self)
En fonction du nom de l'enquête renseigné on reçoit le type d'infraction  
PRE: -   
POST: Renvoie le type d'infraction (contravention, délit, crime)  
### Méthode 3 : liens_enquete(self)
Trouve les enquête potentiellement lié en analysant les données de l'enquête courante.   
PRE: -   
POST: Renvoie un objet clé/valeur avec les identifiants et nom des enquêtes en question.
###  Méthode 4 : historique(self)
Nous donne l'historique des modifications apporté à l'enquête.   
PRE: -   
POST: Renvoie un historique de chaque changement porté sur l'enquête, donc le type de changement et son moment.
### Méthode 5 : classage(self)
Nous permet de classer, déclasser ou mettre en spécial l'état d'une enquête    
PRE: -   
POST: Modifie l'état d'une enquête. Elle peut être classé, en cours, déclassé (on arrête les recherche) ou en attente (on la reporte pour une raison)








