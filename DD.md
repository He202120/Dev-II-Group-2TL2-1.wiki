    """
    Cette classe représente un lieu, avec des informations sur la ville, le code postal et la rue/numéro.

    Attributes:
        ville (str): Le nom de la ville.
        codePostal (int): Le code postal de la ville.
        rueNum (str): La rue et le numéro du lieu.

    Methods:
        __init__(self, ville="", codePostal="", rueNum=""): Initialise un nouvel objet lieu.
        __str__(self): Retourne une représentation en chaîne du lieu.
        getVille(self): Obtient le nom de la ville.
        getCodePostal(self): Obtient le code postal de la ville.
        getRue(self): Obtient la rue et le numéro du lieu.
        setVille(self, valeur): Modifie le nom de la ville.
        setCodePostal(self, valeur): Modifie le code postal de la ville.
        setRue(self, valeur): Modifie la rue et le numéro du lieu.
    """

Pour la classe Personne:  

    """
    Cette classe représente une personne avec diverses informations telles que le nom, le prénom, l'âge, l'adresse,
    le numéro de téléphone, la nationalité et le code d'identité.

    Attributes:
        id (str): L'identifiant unique de la personne.
        nom (str): Le nom de la personne.
        prenom (str): Le prénom de la personne.
        age (int): L'âge de la personne.
        addr (str): L'adresse de la personne.
        tel (str): Le numéro de téléphone de la personne.
        nation (str): Le nom de la nationalité de la personne.
        identityCode (str): Le numéro de registre de la carte d'identité de la personne.

    Methods:
        __init__(self, id, nom="", prenom="", age=0, addr="", tel="", nationalite="", idNationalite=""):
            Initialise un nouvel objet personne.
        __str__(self): Retourne une représentation en chaîne de la personne.
        getNom(self): Obtient le nom de la personne.
        getPrenom(self): Obtient le prénom de la personne.
        getAge(self): Obtient l'âge de la personne.
        getAddr(self): Obtient l'adresse de la personne.
        getTel(self): Obtient le numéro de téléphone de la personne.
        getNat(self): Obtient le nom de la nationalité de la personne.
        getIdC(self): Obtient le numéro de registre de la carte d'identité de la personne.
        setNom(self, valeur): Modifie le nom de la personne.
        setPrenom(self, valeur): Modifie le prénom de la personne.
        setAge(self, valeur): Modifie l'âge de la personne.
        setAddr(self, valeur): Modifie l'adresse de la personne.
        setTel(self, valeur): Modifie le numéro de téléphone de la personne.
        setNat(self, valeur): Modifie le nom de la nationalité de la personne.
        setIdC(self, valeur): Modifie le numéro de registre de la carte d'identité de la personne.
    """
