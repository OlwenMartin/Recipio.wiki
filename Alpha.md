# Version de l'API visée

API version 24 (Nougat)

Test finaux avec ce téléphone : 
- Pixel 2 : 5.0 1080x1920 420dpi
- Android 7.0 x86
- 4096 Mb de Ram
- 6144 Mb de stockage

# Rapport avancement

On s'est concentré sur la réalisation visuel des pages et la navigation entre elles

On a mis en place un NavHost et navController dans le fichier principal RecipeApp. Ce fichier contient aussi le BottomApp bar contanant pour l'instant des boutons pour tester la navigation vers les différentes pages.

On s'est répartis le travail de tel manière :

- Page Splash (Page de démarrage)
   Aucun changement prévu. - Samia
- Page de connexion
   Style : Modification de la police du titre et quelques ajustements visuels.
   Fonctionnalités à coder : Implémentation du bouton "Se connecter". - Samia
- Page d'inscription
   Style : Modification de la police du titre et quelques ajustements visuels.
   Fonctionnalités à coder : Implémentation du bouton "S'inscrire". - Samia
- Page d'accueil
   Style : Réajustements et modifications à prévoir.
   Fonctionnalités à coder :
     - Navigation vers la page des recettes récentes.
     - Navigation vers la page des favoris.
     - Affichage et déroulement de la liste de toutes les recettes et lien vers page consultation depuis celle-ci.
     - Ajout d’une recette.
     - Accès aux paramètres du compte.
     - Redirection de la section filtres par défaut vers la page de recherche avec le filtre appliqué. - Samia
- Page d'ajout/modification - Olwen : lien vers la page ModifyScreen dans la BottomAppBar avec une recette vide = Ajout / page de modification d'une recette est consultable. 
Fonctionnalités à coder : 
     - modification de la recette et mise à jour de celle ci (lien firebase).
- Page de consultation - Olwen : Affiche la recette passée en paramètre de RecipeScreen avec également des boutons pour passer la recette en favoris et pour aller vers la modification. 
Fonctionnalités à coder :  
     - bouton favoris qui met pas a jour la recette.
     - modification nombre personnes via flèches + mis à jour quantité des ingrédients.
     
- Données de test/firebase - Francis ✅
- Page de recherche - Francis ⚠ Il reste à faire en sorte que l'on puisse cliquer sur la recette pour aller sur la page de consultation
- Principe de navigation - Francis ✅
- V01 du header - Francis ✅
- V01 du footer - Francis ✅
- Implémentation d'un seeder - Francis ✅
- Stocker les recettes dans firebase ❌

# Modifications

modifications mineurs au niveau du l'apparence de l'interface graphique. voir le figma :
https://www.figma.com/proto/SuaYZaMAEB7Zcjuyt1fuRu/Proj-Kotlin?node-id=10-1047&p=f&t=fNozqln98LT1kuBe-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=10%3A1047
