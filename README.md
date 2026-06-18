# Projets Flutter : Exercices et Interface UI

Ce dépôt contient deux parties distinctes : une série de 5 petits exercices d'algorithmique implémentés avec Flutter (`flutExo`), et le développement d'une interface utilisateur complète pour une application de e-commerce (`inerface_ui`).

## 1. Exercices Algorithmiques (`flutExo`)

Le dossier `flutExo` contient 5 fichiers Dart indépendants, chacun résolvant un problème algorithmique classique à l'aide d'une interface graphique simple en Flutter :

- **Exercice 5 (`exercice5.dart`) - Impôt Zorglub :**
  Détermine si un utilisateur est imposable en fonction de son âge et de son sexe (Hommes > 20 ans, Femmes entre 18 et 35 ans).
  
- **Exercice 10 (`exercice10.dart`) - Contrôle de Saisie :**
  Oblige l'utilisateur à saisir un nombre spécifiquement compris entre 10 et 20, avec des messages d'erreur gérés dynamiquement.

- **Exercice 12 (`exercie12.dart`) - Table de Multiplication :**
  Affiche une liste générée dynamiquement représentant la table de multiplication (de 1 à 10) du nombre saisi par l'utilisateur.

- **Exercice 14 (`exercie14.dart`) - Calcul de Factorielle :**
  Un outil qui prend un entier positif en entrée et calcule sa factorielle (n!) à l'aide d'une boucle.

- **Exercice 20 (`exercie20.dart`) - Tableau de Notes :**
  Comporte un formulaire générateur de 9 champs pour entrer des notes. Le programme valide que chaque note est bien comprise entre 0 et 20 avant d'afficher le récapitulatif.

## 2. Application React UI - Fashion Store (`inerface_ui`)

Le dossier `inerface_ui` est un projet Flutter complet qui reproduit la maquette visuelle d'une application mobile de boutique de vêtements. 

L'écran principal implémenté (`SearchResultScreen`) comprend plusieurs éléments d'UI avancés :
- **Top Bar & Search :** Une barre de navigation épurée couplée à une barre de recherche textuelle et un bouton de filtrage.
- **Catégories Dynamiques :** Un défilement horizontal de puces (chips) permettant de sélectionner des catégories (Women's, Men's, Kids...).
- **Grille de Produits (Product Grid) :** Une présentation en grille à deux colonnes des articles. Chaque carte produit affiche une image, des textes formatés (titre, description, prix), des indicateurs de couleur, ainsi que des boutons flottants pour les favoris et le panier.
- **Bottom Navigation Bar :** Une barre de navigation personnalisée située en bas, dotée d'animations subtiles lors de la sélection des onglets.

Ce sous-projet démontre l'utilisation esthétique des containers imbriqués, des piles (`Stack`), du placement d'image network, de l'affichage en grille et de la gestion avancée des couleurs et thèmes dans Flutter.
