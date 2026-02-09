# Inventaire de Courses et Recettes (Mode Local)

Application web statique pour gérer un inventaire d’articles de courses, créer des recettes et planifier les repas de la semaine. Le stockage des données se fait entièrement en local via `localStorage` du navigateur (aucun serveur requis).

## Aperçu
- Inventaire des articles avec quantités, unités et seuil d’alerte
- Ajout, modification, suppression et filtrage en temps réel
- Création de recettes (ingrédients + instructions)
- Planification des déjeuners et dîners pour chaque jour de la semaine
- Suggestions d’achat basées sur les recettes planifiées

## Fonctionnement et Persistance
- Stockage 100% local dans votre navigateur
- Clés utilisées:
  - `inventaire_articles` pour l’inventaire
  - `inventaire_recettes` pour les recettes
  - `inventaire_weekplan` pour le plan de semaine
- Les données restent sur l’appareil et le navigateur utilisés

## Synchronisation entre appareils
Actuellement, il n’y a pas de synchronisation automatique entre appareils (compte Google ne synchronise pas le `localStorage`). Options possibles à l’avenir:
- Intégrer Firebase (Auth + Firestore) pour une synchro multi‑appareils
- Intégrer Supabase (Auth + Postgres)
- Ajouter Export/Import JSON dans l’UI pour transfert manuel

## Prérequis
- Navigateur moderne (Chrome, Edge, Firefox, Safari)
- Connexion internet uniquement pour charger les icônes Font Awesome (ou remplacer par des icônes locales si nécessaire)

## Démarrage
1. Télécharger ou cloner le projet
2. Ouvrir `index.html` et `recettes.html` directement dans le navigateur
3. Commencer à saisir vos articles et recettes; les données sont mémorisées automatiquement

## Fichiers Principaux
- `index.html`: Inventaire des articles
- `recettes.html`: Recettes et planification hebdomadaire
- `style.css`: Styles et responsive
- `script.js`: Logique de l’inventaire (CRUD localStorage)
- `recettes.js`: Logique des recettes et du plan de semaine (localStorage)

## Utilisation
- Inventaire:
  - Ajouter un article (nom, quantité, unité, seuil d’alerte)
  - Modifier/Supprimer via les boutons de chaque item
  - Rechercher et filtrer par statut (en stock, stock faible, rupture)
- Recettes:
  - Ajouter une recette avec ingrédients et instructions
  - Modifier/Supprimer une recette
  - Planifier les repas (déjeuner/dîner) pour chaque jour
  - Générer automatiquement les suggestions d’achat

## Limitations Connues
- Pas de synchronisation entre appareils
- Données limitées au navigateur (effacées si le stockage du site est vidé)

## Crédit
- Créé par **Amine BOUZIRI** — [portfolio](https://portfolio-bouziri.netlify.app/)

