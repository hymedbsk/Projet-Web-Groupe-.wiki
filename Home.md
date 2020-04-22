# Développement informatique avancé : Web

**Groupe 16 - EPHEC Entreprendre**

[Accéder à l'environnement web de ce projet](http://entreprendre.che2-ephec.be/)

## Présentation du projet

### Problématique

Ephec Entreprendre a pour objectif d'accompagner, de former des étudiants dit “entrepreneur”.
Cependant, Ephec Entreprendre ne dispose pas encore de plateforme permettant aux étudiants de s’entraider en dispensant des séances sur des thèmes choisis par les étudiants.

### Objectif de l’application web

Le projet consiste à créer une plateforme de mise en contact d'étudiants prestataires de services avec des étudiants entrepreneurs présentant des demandes à réaliser en tant que jobs étudiants.
La plateforme doit être facile d’utilisation tant sur ordinateur que sur appareil mobile (tablette et smartphone).

## Membres du groupe et workshop

_**Hymed Boussaklatan**_

* NodeJS
* JQuery
* PHP
* ReactJS

_**Melvin Campos Casares**_

* Python
* Flask
* PHP
* ReactJS
* Git

_**Antoine Hoebaer**_

* JS/JQuery
* PHP
* ReactJS
* Git

## Technologies utilisées

* Laravel
* MariaDB _(MySQL pour les tests préliminaires)_
* Bootstrap
* JQuery

## Documents générés/utilisés et schémas

Le schéma de notre base de données est disponible à l'adresse suivante : [Diagramme de classes UML](https://github.com/hymedbsk/Projet-Web-Groupe-/blob/master/Base%20de%20donn%C3%A9es/base%20de%20donn%C3%A9e%20web.pdf)

Voici le schéma de notre base de données : ![Schéma du diagramme de classes UML](https://github.com/hymedbsk/Projet-Web-Groupe-/blob/master/doc/schema-db.png)

## Rapports intermédiaires

Notre rapport d’analyse et cahier de charges est disponible sur GitHub à l’adresse suivante : [Rapport d'analyse](https://github.com/hymedbsk/Projet-Web-Groupe-/blob/master/doc/Cahier_des_charges_groupe_16.pdf)

Nos rapports futurs seront disponible dans le dossier prévu à cet effet sur GitHub : [Repository GitHub > doc](https://github.com/hymedbsk/Projet-Web-Groupe-/tree/master/doc)

## Maquettes d'écrans

![Accueil du site internet](https://github.com/hymedbsk/Projet-Web-Groupe-/blob/master/doc/maquette-accueil.png)

![Menu en Responsive Design lorsque sur mobile)](https://github.com/hymedbsk/Projet-Web-Groupe-/blob/master/doc/maquette-menuResponsive.png)

## Backlog avec user stories

**En tant qu’utilisateur lambda je voudrai :**						

* Pouvoir accéder à un site clair et bien organisé.				
* Pouvoir poser des questions à travers un formulaire de contact. 
* Pouvoir accéder aux différentes informations sur Ephec Entreprendre.
* Pouvoir utiliser le site aisément sur smartphone.

**… afin d’ :**

* Obtenir des informations sur Ephec Entreprendre.

**En tant qu’étudiant prestataire je voudrai :**

* Pouvoir publier une annonce.
* Pouvoir m’inscrire sur le site en tant qu’étudiant prestataire.
* Pouvoir me connecter.
* Pouvoir accéder à mon compte.
* Pouvoir voir mes données personnelles.
* Pouvoir modifier mes données personnelles.
* Pouvoir voir quand auront lieu les activités.
* Pouvoir contacter les professeurs.
* Pouvoir changer mon statut d’étudiant prestataire à étudiant entrepreneur.
* Pouvoir demander à supprimer mon compte.

**… afin de :**

* Pouvoir gérer mes données personnelles.
* Pouvoir prester une/plusieurs séance(s).
* Pouvoir participer à la/aux séance(s).

**En tant que professeur je voudrai :**

* Pouvoir accéder à la liste des demandes et offres d’étudiants.
* Pouvoir créer une séance sur base de l’offre et de la demande des étudiants.
* Pouvoir ajouter des étudiants à la/aux séance(s).
* Pouvoir valider l’inscription des étudiants aux séances.
* Pouvoir contacter les étudiants.
* Pouvoir supprimer mon compte.

**… afin de :**

* Pouvoir créer des séances.
* Pouvoir attribuer des élèves à ces séances.
* Pouvoir informer les étudiants de leur(s) inscription(s) à la/aux séance(s).

**En tant qu’étudiant entrepreneur je voudrai :**

* Pouvoir m’inscrire en tant qu’étudiant entrepreneur.
* Pouvoir poster une annonce sur la plateforme.
* Pouvoir voir quand auront lieu les activités.
* Pouvoir me connecter.
* Pouvoir voir mes données personnelles.
* Pouvoir modifier mes données personnelles.
* Pouvoir changer mon statut d’étudiant entrepreneur à étudiant prestataire.
* Pouvoir demander à supprimer mon compte.

**… afin de :**

* Pouvoir demander une/plusieurs séances sur un sujet précis.
* Pouvoir gérer son compte et ses données personnelles.
* Pouvoir participer à la/aux séance(s).

### User stories primordiales

1. Pouvoir accéder à un site clair et bien organisé
  * Critère de réussite :
    * Le site doit être complet et doté de toutes les fonctionnalités nécessaires.
    * Le site est “Responsive Design” et s’adapte à la résolution d’écran sur lequel il est affiché.
  * Description :
    * Le site doit être agréable visuellement et clair pour l’utilisateur, il doit pouvoir trouver toutes les informations sans problèmes ni perte de temps. Les boutons, les textes, les formulaires, le site dans son ensemble est bien agencé. 

2. Pouvoir publier une annonce sur le site
  * Critère de réussite :
    * L’utilisateur doit pouvoir se connecter au site.
    * L’utilisateur doit pouvoir compléter un formulaire et l’envoyer.
    * L’annonce doit pouvoir être sauvegardée et affichée.
  * Description :
    * Les étudiants entrepreneurs/prestataires peuvent remplir et envoyer des formulaires pour s’inscrire/offrir une séance.

3. Pouvoir créer une séance sur base de l’offre et de la demande des étudiants
  * Critère de réussite :
    * Les étudiants entrepreneurs peuvent créer des annonces de demandes.
    * Les étudiants prestataires peuvent créer des annonces d’offres.
    * Les professeurs peuvent avoir accès aux demandes et aux demandes des étudiants.
    * Les professeurs doivent pouvoir créer des séances.
    * Les professeurs doivent pouvoir ajouter des étudiants à ces séances.
  * Description :
    * Les professeurs peuvent visualiser la liste des offres de séances ainsi que celle des demandes pour pouvoir créer des séances en adéquation avec l’offre et la demande.

## Ressources

### Liens

* GitHub : <https://github.com/hymedbsk/Projet-Web-Groupe-/>
* Jira (accessible sur invitation uniquement) : <https://ephec-entreprendre.atlassian.net/secure/BrowseProjects.jspa> 

### Références

_**Laravel et site web :**_

  * https://laravel.com/docs/5.8/
  * https://laravel.com/docs/5.8/middleware 
  * https://api.jquery.com/
  * https://getbootstrap.com/docs/4.4/getting-started/introduction/

_**Base de données :**_

  * https://dev.mysql.com/doc/
  * https://mariadb.org/documentation/

_**DomPDF :**_

  * https://github.com/dompdf/dompdf 
  * https://dompdf.github.io/ 

## Manuels d'installation et utilisation

A l’heure actuelle, aucun manuel d’installation et/ou d’utilisation n’a encore été réalisé.
Il est prévu que suivant l’avancement du projet, nous en fassions un.
