<html>
<body>
<!--StartFragment--><p><strong>Rôle</strong> : Ce fichier gère la connexion à la base de données et contient les fonctions réutilisables pour les opérations CRUD (Create, Read, Update, Delete) sur les contacts.</p><h4>Description des fonctions</h4><ul><li><strong><code>connectDB()</code></strong> : Connecte l'application à la base de données <code>contacts_db</code> en créant la base et la table <code>contacts</code> si elles n'existent pas. Si la table est vide, insère un contact de test initial.</li><li><strong><code>addContact($nom, $email, $telephone)</code></strong> : Insère un nouveau contact dans la base de données.</li><li><strong><code>getContact($id)</code></strong> : Récupère les informations d'un contact par son ID.</li><li><strong><code>updateContact($id, $nom, $email, $telephone)</code></strong> : Met à jour les informations d'un contact existant.</li><li><strong><code>deleteContact($id)</code></strong> : Supprime un contact de la base de données en fonction de son ID.</li></ul><h4>Exemple de structure de la table</h4><p>La table <code>contacts</code> a la structure suivante :</p>
Colonne | Type | Description
-- | -- | --
id | INT, AUTO_INCREMENT, PRIMARY KEY | Identifiant unique du contact
nom | VARCHAR(100) | Nom du contact
email | VARCHAR(100), UNIQUE | Email du contact
telephone | VARCHAR(15) | Numéro de téléphone du contact

<!--EndFragment-->
</body>
</html>