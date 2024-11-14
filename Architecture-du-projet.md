## Organisation :
* Les fichiers de styles ce trouve dans 'TP2/css/.'
* Le fichier de connexion à la base de donnée "db.php" ce trouve dans 'TP2/includes/.'
* Le fichier comprenant les fonctions "logique.php" ce trouve dans 'TP2/includes/.'
* Les fichiers des pages ce trouve dans 'TP2/pages/.'

![image](https://github.com/user-attachments/assets/c49fb037-5869-4297-b287-d60bce29baa9)

## `db.php`

**Rôle** : Ce fichier gère la connexion à la base de données et contient les fonctions réutilisables pour les opérations CRUD (Create, Read, Update, Delete) sur les contacts.

### Description des fonctions

- **`connectDB()`** : Connecte l'application à la base de données `contacts_db` en créant la base et la table `contacts` si elles n'existent pas. Si la table est vide, insère un contact de test initial.
- **`addContact($nom, $email, $telephone)`** : Insère un nouveau contact dans la base de données.
- **`getContact($id)`** : Récupère les informations d'un contact par son ID.
- **`updateContact($id, $nom, $email, $telephone)`** : Met à jour les informations d'un contact existant.
- **`deleteContact($id)`** : Supprime un contact de la base de données en fonction de son ID.

### Exemple de structure de la table

La table `contacts` a la structure suivante :

| Colonne      | Type                              | Description                            |
|--------------|-----------------------------------|----------------------------------------|
| `id`         | INT, AUTO_INCREMENT, PRIMARY KEY  | Identifiant unique du contact          |
| `nom`        | VARCHAR(100)                      | Nom du contact                         |
| `email`      | VARCHAR(100), UNIQUE              | Email du contact                       |
| `telephone`  | VARCHAR(15)                       | Numéro de téléphone du contact         |


<hr><h3><code>add_contact.php</code></h3><p><strong>Rôle</strong> : Ce fichier affiche un formulaire permettant d'ajouter un contact et traite la soumission pour insérer le contact dans la base de données.</p><h4>Fonctionnalités</h4><ul><li><strong>Affichage du formulaire d'ajout</strong> : Affiche un formulaire pour saisir le nom, l'email, et le numéro de téléphone.</li><li><strong>Validation des données</strong> :<ul><li>Vérifie que le nom n'est pas vide et ne dépasse pas 100 caractères.</li><li>Valide le format de l'email et du numéro de téléphone (10 à 15 chiffres).</li><li>Vérifie que l'email est unique.</li></ul></li><li><strong>Traitement de la soumission</strong> : Si les validations sont réussies, le contact est inséré dans la base de données.</li></ul><hr><h3><code>edit_contact.php</code></h3><p><strong>Rôle</strong> : Ce fichier permet de modifier un contact existant. Il charge les informations actuelles du contact, affiche un formulaire pré-rempli, et applique les modifications après validation.</p><h4>Fonctionnalités</h4><ul><li><strong>Affichage du formulaire de modification</strong> : Pré-remplit le formulaire avec les informations actuelles du contact pour que l'utilisateur puisse les modifier.</li><li><strong>Validation des données</strong> :<ul><li>Les mêmes validations que pour l'ajout sont appliquées.</li><li>Vérifie que l'email est unique pour tous les autres contacts (à l'exception du contact actuel).</li></ul></li><li><strong>Mise à jour des informations</strong> : Si les validations sont réussies, les informations du contact sont mises à jour.</li></ul><hr><h3><code>index.php</code></h3><p><strong>Rôle</strong> : Ce fichier affiche la liste des contacts dans un tableau, avec des options pour ajouter, modifier ou supprimer chaque contact.</p><h4>Fonctionnalités</h4><ul><li><strong>Affichage des contacts</strong> : Récupère tous les contacts de la base de données et les affiche sous forme de tableau HTML.</li><li><strong>Actions sur les contacts</strong> : Chaque contact a des liens pour le modifier ou le supprimer.</li><li><strong>Lien pour ajouter un contact</strong> : Un bouton ou un lien permet d'accéder à <code>add_contact.php</code> pour créer un nouveau contact.</li></ul><hr><h3><code>delete.php</code></h3><p><strong>Rôle</strong> : Ce fichier supprime un contact de la base de données en fonction de l'ID passé en paramètre.</p><h4>Fonctionnalités</h4><ul><li><strong>Suppression d'un contact</strong> : Utilise l'ID passé dans l'URL pour supprimer le contact correspondant de la base de données.</li><li><strong>Redirection</strong> : Après la suppression, l'utilisateur est redirigé vers <code>index.php</code>.</li></ul><!--EndFragment-->
</body>
</html>