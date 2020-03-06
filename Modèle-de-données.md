# Outil
* ID (clé primaire)
* Type (clé étrangère -> ID Type)
* Nom
* Nombre

# Type
* ID (clé primaire)
* Nom (consommable|unique)

# Personne
* ID (clé primaire)
* Nom
* Secteur
* EstResponsable (true|false)

# Secteur
* ID (clé primaire)
* Nom
* Responsable (clé étrangère -> ID Utilisateur)

# Location
* ID (clé primaire)
* Date
* Concerne (clé étrangère -> ID Outils)
* Locataire (clé étrangère -> ID Utilisateur)
* EstTermine (true|false)

# Alerte
* ID (clé primaire)
* Date
* EstVue (true|false)
* Concerne (clé étrangère -> ID Outils)