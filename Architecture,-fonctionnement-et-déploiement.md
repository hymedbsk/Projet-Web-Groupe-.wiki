# Présentation architecture

Laravel suit l’architecture MVC : chaque table de la base de données possède un modèle qui est utilisé par les contrôleurs lorsqu’il faut récupérer des données ou en enregistrer. 
La récupération se fait dans le contrôleurs mais une partie de la manipulation se passe également dans la vue. 

Par exemple lorsque l’on doit récupérer tous les étudiants pour les afficher, le contrôleur récupère les données à travers le model et les stock dans une variable qu’il envoie à la vue. La vue la récupère et la parcourt avec un foreach() pour afficher les données.

## Arborescence d’une application Laravel en 5.8

* app: contient les éléments essentiels de l'application tout ce qui concerne la communication donc des contrôleurs des routes à tous les fournisseurs de services.
* bootstrap : Contient les scripts d'initialisation de laravel pour le chargement automatique des classes, fixations de l'environnement et des chemins;
* config: Contient toute les configurations: app, auth,cache, etc;
* database : Contient les migrations et population;
* public: Contient tout ce qui doit apparaître dans le dossier public du site (css, image, js);
* resources: Contient les vues, fichier de langage et assets;
* routes : Contient tout le routage de l’application
* storage: Contient les données temporaires de l'application (cache, vue compilées, clés de session);
* tests: C’est le dossier réservé au test unitaire


# Fonctionnement du site 
Le site web est divisée en 2 parties, la partie étudiante et la partie professeur, qui dispose de plus de fonctionnalités et de droits que la première (gestion des événements, gestion des droits, validation des étudiants, …).

Pour commencer les étudiants doivent s’inscrire .
Étant une plateforme réservé aux élèves de l’Ephec, pour pouvoir accéder à la plateforme et y ajouter une annonce, les données entrées par l’étudiant lors de l’inscription (comme le matricule) devront être validées par un professeur. 

Une fois connecté et approuvé, un étudiant peut ajouter une annonce, afficher les événements auxquels il est inscrit ou encore consulter les annonces déjà existantes.

De leur coté, les professeurs gèrent la vérification des nouveaux inscrits, les étudiants et les séances. Un professeur peut créer une nouvelle séance et y inscrire des étudiants.


# Déploiement
L’installation et la configuration du service web et de la base de donnée s’est entièrement faite sous Docker.
En ce qui concerne le web nous avons créé le Dockerfile qui a été construit via Docker Hub et nous en avons utilisé l’image.
A l'inverse, nous avons utilisé une image officiel de Mariadb pour la base de donnée ainsi qu’un fichier d’environnement pour y stocker les logs.
Pour exécuter les containers, nous faisons appel à un docker-compose.

### Infrastructure du site web 
![Schéma de l'infrastructure du site](https://github.com/hymedbsk/Projet-Web-Groupe-/blob/master/doc/Sch%C3%A9ma%20r%C3%A9seau.png)

Pour le déploiement nous avons utilisé Filezilla pour transférer les dossiers de l’application dans le serveur. Ensuite nous avons utilisé la commande :

`docker cp SourcePath container:DestPath` 

pour copier les dossiers dans le container.
