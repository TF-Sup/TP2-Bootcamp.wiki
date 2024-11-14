Documentation de l'application de gestion de contacts
Cette application est une gestion de contacts simple en PHP, permettant d'ajouter, modifier, supprimer, et afficher des contacts. Elle utilise PDO pour la connexion à la base de données et inclut des validations de données et des protections de sécurité.

Architecture du projet : [Here](https://github.com/TF-Sup/TP2-Bootcamp/wiki/Architecture-du-projet)

index.php
Rôle : Ce fichier affiche la liste des contacts dans un tableau, avec des options pour ajouter, modifier ou supprimer chaque contact.

Fonctionnalités
Affichage des contacts : Récupère tous les contacts de la base de données et les affiche sous forme de tableau HTML.
Actions sur les contacts : Chaque contact a des liens pour le modifier ou le supprimer.
Lien pour ajouter un contact : Un bouton ou un lien permet d'accéder à add_contact.php pour créer un nouveau contact.
delete.php
Rôle : Ce fichier supprime un contact de la base de données en fonction de l'ID passé en paramètre.

Fonctionnalités
Suppression d'un contact : Utilise l'ID passé dans l'URL pour supprimer le contact correspondant de la base de données.
Redirection : Après la suppression, l'utilisateur est redirigé vers index.php.