# Version de l'API visée

API version 24 (Nougat)

Test finaux en emulateur avec ce téléphone :

- Pixel 2 : 5.0 1080x1920 420dpi
- Android 7.0 x86
- 4096 Mb de Ram
- 6144 Mb de stockage

# Rapport avancement

Olwen :

- Finalisation de la partie visuelle de la page de modification/ajout de recettes.
  Tous les champs de textes sont modifiable. On peut modifier le nombre de personnes via les flèches. On peut ajouter et supprimer les tags, ingredients et étapes.
- Finalisation de la partie visuelle de la page de consultation de recettes.
  On peut changer le nombre de personnes ce qui change la quantité de chaque ingrédients.
  Le bouton favoris est bien modifié lorsque l'on clique dessus.

Samia :

- Implémentation de l’authentification: permettre à un utilisateur de se créer un compte et de se connecter.
- Gestion de la récupération des recettes (pour les recettes récentes, favorites et toutes les recettes)
- Écran d’accueil (HomeScreen) : affichage des sections "Récents", "Favoris" et "Toutes les recettes", avec navigation vers les écrans correspondants.
- Implémentation de la page d’affichage des recettes favorites (FavoriteRecipesScreen) : les recettes favorites dee l'utilisateur connecté sont récupérées et affichées dans une grille. Un message s'affiche si aucune recette n’est favorite.
- Implémentation de l’écran des recettes récentes : affichage des 8 dernières recettes ajoutées.
- Implémentation de l’écran listant toutes les recettes disponibles.
- Modification fonctionnelle + retour sur page de recette aprés confirmation de modification.
- Ajout au favoris.

Francis :

- Sauvegarde d'une recette
- Sélection et sauvegarde d'une image
- Affichage des images sur la page d'accueil, recherche, etc
- Page de catégorie
- Page de recherche

# Fonctionalités à faire

- Possibilité d'utiliser la camera pour les photos des recettes.
- Suppression fonctionnelle et retour sur home si suppression.
- Retour à la page home après ajout d'un nouvelle recette.
- Retour à la page de connection après inscription.
- On ne peut pas mettre d'accents dans l'ajout de recette
- Clavier cache des éléments
- Champs obligatoires dans l'ajout de recette
- Éviter de dupliquer le bouton de sauvegarde/ajout
- Ménage du code (string hardcodée, etc)
- Petit bug dans l'affichage des ingrédient (consultation recette)
- Vérifier avec le prof s'il est préférable de passer le navController partout ou si on devrait passer le contenu du onClick
- Éviter à l'utilisateur de se connecter à chaque ouverture de l'application
- Bug lorsque l'on efface le temps

# Modifications

Abandon du scrolling sans toucher l'écran via le capteur de mouvement.
Possibilité de le faire via la caméra malgrès sa consommation énergétique.

# Retour tests 

- Vérifier l'input de   quantité des ingrédients
- Bouton   valider en bas de la recette
- bug ingrédients
- redirection après sign up et   ajout recette
- ne pas se connecter à chaque fois     
- Textfield modifiable même quand on est pas en mode édition
- Bug du   time,
- ajouter trigger pour descendre le clavier lorsqu'on appuie ailleur que   sur le clavier
- Clavier cache ce que l'on écrit
































































