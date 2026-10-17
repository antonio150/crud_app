# Application CRUD de gestion des personnes

Application web construite avec Symfony pour gérer une liste de personnes.

## Fonctionnalités

- Afficher la liste des personnes.
- Consulter la fiche d'une personne.
- Ajouter une personne.
- Modifier une personne.
- Supprimer une personne.

Chaque personne possède un identifiant et les champs `nom`, `prenom` et `age`. Ces trois champs sont facultatifs dans le modèle actuel.

## Technologies

- PHP 8.2 ou supérieur
- Symfony 7.4
- Doctrine ORM et Doctrine Migrations
- MariaDB/MySQL
- Composer

## Installation et démarrage

Les commandes ci-dessous sont à exécuter depuis la racine du projet.

1. Installer les dépendances PHP :

   ```bash
   composer install
   ```

2. Créer une base MariaDB/MySQL et configurer la connexion dans un fichier `.env.local` à la racine du projet. Remplacez les valeurs d'exemple par celles de votre environnement :

   ```dotenv
   DATABASE_URL="mysql://db_user:db_password@127.0.0.1:3306/crud_app?serverVersion=mariadb-10.4.27&charset=utf8"
   ```

3. Créer la base de données si elle n'existe pas, puis appliquer les migrations :

   ```bash
   php bin/console doctrine:database:create --if-not-exists
   php bin/console doctrine:migrations:migrate
   ```

4. Démarrer le serveur de développement. Avec Symfony CLI :

   ```bash
   symfony server:start
   ```

   À défaut, avec le serveur PHP intégré :

   ```bash
   php -S 127.0.0.1:8000 -t public
   ```

Ouvrez ensuite l'URL indiquée par Symfony CLI ou `http://127.0.0.1:8000`.

## Commandes utiles

```bash
# Afficher les routes disponibles
php bin/console debug:router

# Vérifier l'état des migrations
php bin/console doctrine:migrations:status

# Exécuter les tests
php bin/phpunit

# Arrêter le serveur Symfony CLI
symfony server:stop
```

## Base de données avec Docker Compose

Les fichiers `compose.yaml` et `compose.override.yaml` démarrent PostgreSQL, alors que la configuration locale et la migration actuelle ciblent MariaDB/MySQL. Pour suivre les étapes d'installation ci-dessus, utilisez donc une instance MariaDB/MySQL. Le service PostgreSQL fourni par Docker Compose n'est pas directement compatible avec la migration actuelle.
