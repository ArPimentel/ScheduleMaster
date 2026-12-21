# ScheduleMaster

Application de gestion de tâches (« Mes Todos ») : créer des listes,
ajouter / modifier / supprimer des tâches avec date de fin, et filtrer
l'affichage des tâches terminées. Projet d'apprentissage full-stack,
accompagné de ses documents de conception (dictionnaire de données,
MCD / MLD / MPD et maquettes en PDF à la racine du dépôt).

## Stack

- **Front-end** (`frontend/`) : Vue 3.2, Vue CLI 4, Axios
- **Back-end** (`backend/`) : Java 17, Spring Boot 3.0.6, Spring JDBC
  (`NamedParameterJdbcTemplate`), PostgreSQL, Lombok
- **Base de données** : PostgreSQL — schéma dans `requetesSQL.sql` et
  `backend/src/main/resources/db/V1__todo.sql` (tables `liste` et `todo`)

## API back-end

| Méthode | Route         | Rôle                              |
| ------- | ------------- | --------------------------------- |
| GET     | `/listes`     | Lister les listes                 |
| POST    | `/listes`     | Créer une liste                   |
| GET     | `/todos`      | Lister les tâches (`?finished=`)  |
| GET     | `/todos/{id}` | Détail d'une tâche                |
| POST    | `/todos`      | Créer une tâche                   |
| PUT     | `/todos/{id}` | Modifier une tâche                |
| DELETE  | `/todos/{id}` | Supprimer une tâche               |

## Lancer le projet

Prérequis : JDK 17, PostgreSQL, Node.js et npm.

```bash
# 1. Base de données : créer la base et les tables (voir requetesSQL.sql)
# 2. Back-end
cd backend
./mvnw spring-boot:run

# 3. Front-end (dans un autre terminal)
cd frontend
npm install
npm run serve
```

## Structure

```text
frontend/src/
  App.vue          page principale (listes + tâches)
  components/      AjouterListe, AjouterTodo, ModifierTodo, TodoComponent
backend/src/main/java/com/ScheduleMaster/todo/
  controller/      ListeController, TodoController
  service/         logique métier
  repository/      accès base de données (JDBC)
  dto/             Liste, Todo
  orchestrator/    coordination liste + tâches
```

## État du projet

Prototype d'apprentissage, pas une application de production :

- Le front-end appelle `http://localhost:3000` (format type json-server,
  voir `frontend/bdd.json`) alors que le back-end Spring Boot écoute par
  défaut sur le port 8080 : le branchement front ↔ back reste à harmoniser.
- La configuration de la base de données est codée en dur dans
  `AppConfig.java` ; à externaliser (variables d'environnement) avant tout
  usage réel, et ne jamais committer d'identifiants réels.
- Le fichier `backend/_gitignore` est mal nommé (underscore) et donc
  inactif ; un `.gitignore` racine a été ajouté. Les dossiers déjà suivis
  par Git (`.idea/`, `backend/target/`) restent suivis tant qu'ils ne sont
  pas retirés explicitement de l'index.
- Les fonctions annoncées au départ (profils, calendrier avec alarmes,
  invitations, activités des enfants) ne sont pas implémentées : seul le
  périmètre listes + tâches ci-dessus existe dans le code.
