### Que faut-il protéger ? 

Les données sensibles forment une catégorie particulière des données personnelles. Comme les mots de passe ou messages envoyés. Personne ne voudrait que ses informations soient récupérées vie des injections Sql et ré-utilisées voir vendus.
Mais il ne faudrait pas qu’un utilisateur accède à un panneau de contrôle réservé aux administrateurs ou que des bots inonde notre serveur avec des faux comptes.
C’est pourquoi on a mis en place plusieurs boucliers qui protègent notre site web de toute sorte de menace.

**Différentes menaces** : 

* Attaque CSRF (Cross-site Request Forgeries);
* Attaque par force brute; 
* Les injections SQL;
* L’hameçonnage;

### Authentification :

**ReCaptcha V2 :** La mise ne place d’un reCaptcha permet d’arrêter les bots et de protéger notre serveur.

**Mot de passe :** Le mot de passe doit faire au minimum 8 caractères et nous utilisons un hachage Bcrypt sécurisé pour stocker les mots de passe des utilisateurs. Mais l’application  se chargera aussi de vérifier le mot de passe Bcrypt par rapport à la version non hachée fournie par l'utilisateur. Ainsi on limite le vol de compte et les attaque par force brute.

**Vérification par Email :** Une fois qu’un utilisateur s’inscrit il est redirigé vers une page qui bloque tout les accès   tant qu’il n’a pas validé son addresse mail via le liens qui lui a été envoyer par mail. Cela nous permet d’éviter les faux compte.

**Vérification par matricule :** Après avoir validé son email l’utilisateur n’a toujours aucun accès à la plateforme.
La plateforme est réservée aux étudiants de l’Ephec et chaque étudiant possède un matricule  unique, le matricule sera donc vérifié par un administrateur qui pourra décider si l’utilisateur peut ou non accéder à la plateforme.

### Requête HTTP :
**Middleware :** Le middleware fournit un mécanisme pratique pour filtrer les requêtes HTTP entrant dans l’application. 
Dans la méthode handle on récupère l’utilisateur en cours **($request->user())** et on teste s’il s’agit d’un administrateur **($user->role === ‘admin’)**.
Grâce au middleware on peut aussi bloquer les urls pour un certain type d’utilisateur celà permet donc d’éviter qu’un utilisateur simple est accès au panneau d’administration.

**Le throttle :** En cas d’un certain nombre de connexions avortées (5 par défaut) on bloque l’accès pour le couple « email / adresse IP » pendant une minute.
Mais permet aussi de limiter les connexions et transaction, et requête pour éviter d’inonder et de bloquer le serveur.

**La  protection CSRF :** L’application génère automatiquement un "token" **CSRF** pour chaque session utilisateur active gérée par l'application. Ce jeton est utilisé pour vérifier que l'utilisateur authentifié est bien celui qui fait les demandes à l'application.
Chaque fois qu’un formulaire HTML  est utilisé dans l’application, un champ de jeton **CSRF **masqué est inclu dans chaque formulaire afin que le middleware de protection **CSRF **puisse valider la demande.

**Les requêtes de formulaire :** Les requêtes de formulaire est le deuxième mur qui filtre les requêtes http avant qu’elles n'atteignent le contrôleur. Elles vérifient si les données envoyées sont bien conformes à ce qui est attendu.

### Les transactions avec la base de donnée : 

**L'assignation de masse :** Lors de la création d'un nouveau modèle, on transmet un tableau d'attributs au constructeur du modèle. Ces attributs sont ensuite affectés au modèle via une assignation de masse. C'est pratique; cependant, cela peut être un sérieux problème de sécurité lors de la transmission aveugle des entrées utilisateur dans un modèle.
Si l'entrée de l'utilisateur est aveugle est passé dans un model, l'utilisateur est libre de modifier tout et tous les attributs du modèle. Pour cette raison, tous les modèles se protègent contre l'affectation de masse par défaut. En utilisant **fillable[]**, un tableau qui définit les attributs modifiable via ce modèle. Et **guarded **pour la logique inverse.

**Générateur de requête :** Le générateur de requêtes de base de données de l’application fournit une interface pratique et fluide pour créer des requêtes de base de données. Le générateur de requêtes utilise la liaison de paramètre **PDO **pour protéger l’application contre les attaques par injection SQL.



