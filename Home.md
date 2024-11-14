Documentation de l'application de gestion de contacts
Cette application est une gestion de contacts simple en PHP, permettant d'ajouter, modifier, supprimer, et afficher des contacts. Elle utilise PDO pour la connexion à la base de données et inclut des validations de données et des protections de sécurité.

Architecture du projet : [Here](https://github.com/TF-Sup/TP2-Bootcamp/wiki/Architecture-du-projet)


***
## Sécurité et validation des données
* Validation des données côté serveur : Avant d'ajouter ou de modifier un contact, les données sont validées pour éviter les erreurs d'insertion. Les validations incluent la vérification du format des emails et des numéros de téléphone.
* Protection contre les injections SQL : Les requêtes préparées avec PDO sont utilisées pour toutes les opérations de base de données, empêchant ainsi les injections SQL.
* Protection contre les failles XSS : Les données provenant de l'utilisateur sont échappées avec htmlspecialchars() avant d'être affichées dans le HTML, empêchant l'exécution de code malveillant.


***
## Exemple de flux de travail
* Ajouter un contact : **add_contact.php** permet d'ajouter un nouveau contact après avoir vérifié les informations.
* Modifier un contact : **edit_contact.php** permet de mettre à jour un contact existant après validation des nouvelles données.
* Supprimer un contact : **delete.php** permet de supprimer un contact spécifique via son ID.
* Voir tous les contacts :** index.php** affiche la liste de tous les contacts avec des options pour chaque contact.