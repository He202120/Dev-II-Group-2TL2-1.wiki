# Spécifications de Martin
##  Spécifications de la classe "[Personne](https://github.com/He202120/Dev-II-Group-2TL2-1/blob/main/Sp%C3%A9cification%20de%20la%20classe%20Personne.py)"
### Méthode 1 : set_age(self,date)
Modifie la date de naissance d'une personne (en utilisant la classe Date).    
PRE: Le format Jour-Mois-Année doit être respecté  
POST: Va assigner une instance de la classe Date à un attribut de la classe Personne  
### Méthode 2 : get_age(self)
Obtient l'age contenue dans la classe date grâce à la date de naissance de la personne  
PRE: - 
POST: Renvoie l'age de la personne 
## Spécifications de la classe lieu   
### Méthode 3 : creer_map(self,nom_ville, nom_rue, numero_maison)
Crée un carte intéractive et la stock dans un fichier html et génère une erreur si un des champs renseigné n'est pas trouvé.   
PRE: nom_ville, nom_rue et numero_maison doivent être correctement orthographié et exister.  
POST: Permet de stocker dans un attibut de la classe lieux un l'ouverture d'un fichier html  
###  Méthode 4 : nom_complet(self)
Renvoie le nom et le prénom d'une personne en une phrase
PRE: -  
POST: Renvoie une chaine représentant le nom et le prénom d'une personne  
### Méthode 5 : get_addresse(self)
Obtient l'addresse complete d'une personne grâce à son code postal, sa rue, son num de maison  
PRE: -  
POST: Renvoie une chaine représentant l'addresse d'une personne
# Spécifications de Wilfried
## Spécifications de la classe "[Preuve](https://github.com/He202120/Dev-II-Group-2TL2-1/blob/main/Sp%C3%A9cification%20de%20la%20classe%20Preuve.py)"

### Méthode 1 : get_type(self)
obtient le type d'une preuve en fonction du pseudo     
PRE: aucune   
POST: Renvoie le type d' une preuve   
### Méthode 2 : get_pseudo(self)
Obtient le nom d'une preuve en fonction du type   
PRE: aucun  
POST: revoie le nom de la preuve    
### Méthode 3 : get_date(self)
obtient la date a la qu'elle on a ajouter la preuve en question.    
PRE: Le format Jour-Mois-Année doit être respecté  
POST: Renvoie True si le format est  respecté, False sinon 
###  Méthode 4 : get_id(self)
obtient l'id d'une preuve   
PRE: aucun   
POST: Renvoie l'id d'une preuve   
### Méthode 5 : get_lieu(self)
permet d'avoir le lieu où à été trouver une preuve   
PRE: aucun  
POST: Renvoie une chaine représentant le lieu




# Spécifications de Greg
## Spécifications de la classe "[Enquete](https://github.com/He202120/Dev-II-Group-2TL2-1/blob/main/Sp%C3%A9cification%20de%20la%20classe%20Enquete.py)"

### Méthode 1 : get_enquete_type(self)
obtient le type d'une enquête (infractions , délits ,crimes) grâce au niveau de gravité  
PRE: aucun   
POST: renvoie le type d'une enquête   
### Méthode 2 : get_niv_gravit(self)
permet de recevoir le degré de gravité  
PRE: aucun    
POST: revoie le chiffre correspondant au niveau de gravité   
### Méthode 3 : get_date(self)
obtient la date a la qu'elle on a ajouter l'enquête en question.      
PRE: Le format Jour-Mois-Année doit être respecté    
POST: Renvoie True si le format est  respecté, False sinon 
###  Méthode 4 : get_id(self)
obtient l'id d'une enquête     
PRE: aucun     
POST: Renvoie l'id d'une enquête   
### Méthode 5 : get_liste_preuve(self)
obtient la liste des preuves pour une enquête    
PRE: aucun    
POST: Renvoie une liste de toutes les preuves pour une enquête 








