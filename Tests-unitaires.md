## Présentation tests unitaires

Nous avons fait attention à la pertinence et l’utilité des tests unitaires. 

Pour commencer nous testons l'authentification en envoyant une requête à  /login, ce qui 
* vérifie si la vue est présente (testant ainsi si l'utilisateur a toujours accès au formulaire de connection après s'être connecter)
* vérifie si l'utilisateur peut se connecter avec les bons identifiants
* vérifie si après la connection il est bien redirigé vers /home etc.

Ensuite nous testons l’ajout d’annonces en vérifiant que 
le formulaire est bien renvoyé quand on appelle /post/create 
* qu'un utilisateur non-authentifié n'ai accès ni à la plateforme ni au formulaire d’ajout. 
* qu’un utilisateur non propriétaire d’une l’annonce ne peut ni modifier ni supprimer l’annonce.

Et enfin on test les droits des professeurs, on 
* vérifie que seul les utilisateurs avec le statut “professeur” ai accès au panneaux d’administration.
* vérifie que seul les professeurs peuvent utiliser le panneau d’administration.
