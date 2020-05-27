# Présentation architecture

On suit l’architecture MVC, chaque table de la base de données possède un modèle qui est utilisé par les contrôleurs lorsqu’il faut récupérer des données ou en enregistrer. La récupération se fait dans le contrôleurs mais une partie de la manipulation se passe dans la vue. 
Par exemple lorsque l’on doit récupérer tous les étudiants pour les afficher, le contrôleur récupère les données à travers le model et les stocks dans une variable qu’il envoi à la vue. la vue la récupère et la parcours avec un foreach() pour afficher les données.


# Fonctionnement du site 
Le site web est divisée en 2 parties, la partie étudiante et la partie professeur.
Pour commencer les étudiants doivent s’inscrire pour pouvoir accéder à la plateforme et y ajouter une annonce. Étant une plateforme réservé aux élève de l’Ephec une vérification du matricule par les professeurs a été mise en place. 
Une fois connecter un étudiant peut ajouter une annonce ou alors consulter les annonces déjà existante.

Ensuite les professeurs eux gère la vérifications des nouveaux inscrit, les étudiants et les séances. Un professeurs peut créer une nouvelle séance et y inscrire les étudiants.

# Déploiement
L’installation et la configuration du service web et de la base de donnée s’est entièrement faite sous Docker.
En ce qui concerne le web nous avons créé le Dockerfile qui a été construit via Docker Hub et nous en avons utilisé l’image.
A l'inverse, nous avons utilisé une image officiel de Mariadb pour la base de donnée ainsi qu’un fichier d’environnement pour y stocker les logs.
Pour exécuter les containers, nous faisons appel à un docker-compose.

Pour le déploiement nous avons utilisé Filezilla pour transférer les dossiers de l’application dans le serveur. Ensuite nous avons utilisé la commande :

**docker cp **

pour copier les dossiers dans le container.



### Infrastructure du site web 
![Schéma de l'infrastructure du site](https://github.com/hymedbsk/Projet-Web-Groupe-/blob/master/doc/Sch%C3%A9ma%20r%C3%A9seau.png)

Pour le déploiement des dossiers sur le serveur nous avons utiliser Filezilla pour transférer les dossier de l’application dans le serveurs. Ensuite nous utilisons la commande :

`docker cp SourcePath container:DestPath` 

Pour copier les dossiers dans le containers.

