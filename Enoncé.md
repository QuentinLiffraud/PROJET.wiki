On se propose de réaliser une application web J2EE, en respectant au mieux l'architecture MVC (DAO, Contrôleur, JSP).

On utilise la base de données "sample" fournie avec NetBeans.

Schéma de la base de données (SQL) : les clients (CUSTOMER) passent des commandes (PURCHASE_ORDER), les commandes référencent des produits (PRODUCT), les produits appartiennent a des catégories (PRODUCT_CODE), les catégories sont associées à un taux de remise (DISCOUNT_CODE). Les clients sont localisés dans des zones géographiques (MICRO_MARKET).

On développera les tests unitaires du DAO en utilisant la technique présentée dans la partie JDBC : exemple de test avec HsqlDB.

L'application est destinée à deux catégories d'utilisateurs : Les clients et l'administrateur.

Pour les clients :

- Le client doit s'authentifier pour accéder à l'application.

Une fois authentifié, le client peut :

    Editer ses données personnelles (nom, adresse, zone géographique...)
    Editer ses bons de commandes (ajout, modification, suppression).

La base sample ne contenant pas de mots de passe, on utilisera les champs suivants de la table CUSTOMER pour l'authentification :

    login : EMAIL
    password : CUSTOMER_ID


Pour l'administrateur :

- L'administrateur s'authentifie en utilisant un login / password prédéfini dans l'application.

Une fois authentifié, l'administrateur a accès à une série de tableaux de bord graphiques qui lui permettent de visualiser des statistiques sur les commandes saisies :

    Visualiser les chiffres d'affaire par catégorie d'article, en choisissant la période (date de début / date de fin) sur laquelle doit porter la statistique.
    Visualiser les chiffres d'affaire par zone géographique, en choisissant la période (date de début / date de fin) sur laquelle doit porter la statistique.
    Visualiser les chiffres d'affaire par client, en choisissant la période (date de début / date de fin) sur laquelle doit porter la statistique.

Pour l'affichage des graphiques, on utilisera la bibliothèque javascript Google Charts

L'administrateur peut également éditer le contenu de la table "PRODUCT" (ajout, modification, suppression)

Note : les groupes peuvent proposer leur propre sujet, de complexité équivalente : base de données non triviale, possibilité de faire des ajouts/modifications dans la base, opportunité d'avoir une représentation graphique des données.


Remise attendue 

    Le dépôt de sources de l'application, qui doit pouvoir être déployée et exécutée sous netbeans.
        Le dépôt de source doit faire apparaître clairement l'activité des différents membres de l'équipe de développement (commits)
    Le déploiement de l'application sur un cloud public (heroku ou autre).


Pensez à configurer le "committer" git dans le fichier .git/config du projet, ou dans netbeans : Projet-> Git -> Repository -> Open Configuration, ajouter : 

[user]
name = "Georges Untel"
email = Georges.Untel@etud.univ-jfc.fr