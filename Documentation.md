# Documentation

## Résumé de l'application

Cette application est une application de prise de recettes de cuisine.

On peut ajouter des recettes, les modifier, les supprimer et les ajouter à une liste de favoris.
On sauvegarde donc des recettes et on a également la possibilité de rechercher la recette que l'on veut.
Chaque recettes est attribué a un utilisateur. Lors du lancement de l'application pour la première fois on à la possibilité de se connecter ou créer un compte. Nous avons également ajouter un chat bot auquel on peut donner des ingredients et il va nous dire combien de recette nous possedons avec ces ingredients. 

Lors de l'ajout ou la modification on peut mettre une image pour illuster la recette. Pour cela nous avons le choix entre pendre une photo deja présente dans la galerie de notre téléphone ou directement prendre une photo via la camera du téléphone.

Nous avions l'intention d'ajouter une fonctionnalité pour faire défiler l'écran sans le toucher via le capteur de proximité. Malheuresement, le capteur de proximité est une fonction de type boolean : detecte si la main est proche de l'écran ou non et rien d'autre. Donc nous avons exploré d'autres possibilités tel que l'utilisation de la camera avant via une bibliothèque. Cependant, cette option consomme énormement d'énergie nous avons donc abondonné le défilement de l'écran sans le toucher.

## Structure de l'application

### Navigation

Lors du lancement on a un splash screen, puis une page de connection dans laquelle on peut rejoindre la page d'inscription est vise-versa.

Après la connection on arrive sur la page d'accueil. Depuis celle-ci on peut aller sur la page d'ajout (qui est aussi la page de modification avec l'attribut isNew = true). Sur la page d'accueil on peut aller sur des pages qui contiennent des recettes selon différent critères (favoris / recettes récentes). Ainsi que la page de recherche et la page de paramètres et un pop-up avec le chatbot.

La page de paramètres contient des informations sur l'utilisateur mais surtout l'option de se déconnecter.

La page de recherche contient juste un champs de recherche en haut et une liste de recette.

Lorsque l'on clique sur une recette on arrive sur la page de consultation de recette. Depuis celle si on peut cliquer sur un bouton pour ajouter la recette au favoris et cliquer sur un bouton qui nous envoi sur la page de modification avec les champs deja remplis avec les infos de la recette.

### Base de données

Utilisateur : e-mail et mot de passe.

Recettes : 
- Image uri
- Image url
- boolean : isFavorite
- category
- name
- description
- list : tags
- list : étapes (steps)
- list : Ingredient
- number of people
- time
- notes
- id
- date : createdAt

Ingredient : 
- name
- amount
- unit

Utilisation de Firebase Cloud storage. L'utilisateur est uniquement stocker dans Firebase Storage mais les recettes et ingredients on également des data class dans l'application. 

## Code sensible

Le code qui est potentiellement sensible est tous le code qui touche à la base de données car peut-être que nos protocoles ne sont pas assez sécurisé.
