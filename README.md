Inventaire de Courses et Recettes
Une application web responsive pour gérer votre inventaire de courses avec des fonctionnalités CRUD complètes, des alertes de rupture de stock, des suggestions d'achat intelligentes et une authentification utilisateur.

URL de déploiement
L'application est déployée et accessible à l'adresse : https://inventaire-recettes.netlify.app/

Fonctionnalités
🔐 Authentification et Sécurité
Inscription : Création de compte utilisateur avec nom d'utilisateur, email et mot de passe
Connexion : Authentification sécurisée avec JWT (JSON Web Tokens)
Protection des données : Chaque utilisateur accède uniquement à ses propres données
Hachage des mots de passe : Sécurité renforcée avec bcrypt
✅ Fonctionnalités CRUD
Créer : Ajouter de nouveaux articles avec nom, quantité, unité et seuil d'alerte
Lire : Afficher tous les articles avec leurs détails et statuts
Mettre à jour : Modifier les informations des articles existants
Supprimer : Retirer des articles de l'inventaire avec confirmation
🔴 Gestion des ruptures de stock
Affichage en rouge des articles en rupture de stock (quantité = 0)
Affichage en orange des articles avec stock faible (quantité ≤ seuil d'alerte)
Compteur d'alertes en temps réel
💡 Suggestions d'achat
Suggestions automatiques basées sur les articles en rupture ou stock faible
Quantités suggérées calculées intelligemment
Section dédiée qui s'affiche uniquement quand nécessaire
🔍 Recherche et filtrage
Recherche par nom d'article en temps réel
Filtres par statut : Tous, En stock, Stock faible, Rupture de stock
Interface intuitive et responsive
📱 Design responsive
Interface adaptée aux mobiles, tablettes et ordinateurs
Design moderne avec animations fluides
Notifications toast pour les actions utilisateur
Technologies utilisées
Frontend
HTML5 : Structure sémantique
CSS3 : Styles modernes avec variables CSS et animations
JavaScript ES6+ : Logique applicative orientée objet