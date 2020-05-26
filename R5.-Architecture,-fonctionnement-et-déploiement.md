# Présentation architecture

On suit l’architecture MVC, chaque table de la base de données possède un modèle qui est utilisé par les contrôleurs lorsqu’il faut récupérer des données ou en enregistrer. La récupération se fait dans le contrôleurs mais une partie de la manipulation se passe dans la vue. 
Par exemple lorsque l’on doit récupérer tous les étudiants pour les afficher, le contrôleur récupère les données à travers le model et les stocks dans une variable qu’il envoi à la vue. la vue la récupère et la parcours avec un foreach() pour afficher les données.


# Fonctionnement du site 
Le site web est divisée en 2 parties, la partie étudiante et la partie professeur.
Pour commencer les étudiants doivent s’inscrire pour pouvoir accéder à la plateforme et y ajouter une annonce. Étant une plateforme réservé aux élève de l’Ephec une vérification du matricule par les professeurs a été mise en place. 
Une fois connecter un étudiant peut ajouter une annonce ou alors consulter les annonces déjà existante.

Ensuite les professeurs eux gère la vérifications des nouveaux inscrit, les étudiants et les séances. Un professeurs peut créer une nouvelle séance et y inscrire les étudiants.

# Déploiement

Pour le déploiement nous avons utiliser Filezilla pour transférer les dossier de l’application dans le serveurs. Ensuite nous utilisons la commande :

`docker cp SourcePath container:DestPath` 

Pour copier les dossiers dans le containers.

