# ScheduleMaster

Organiser ses tâches par liste pour savoir quoi faire ensuite.

**Démo publique** : https://arpimentel.github.io/portfolio/assets/schedule-master/ (données d'exemple dans le navigateur ; le back Spring Boot se lance en local, voir plus bas).

## Ce que l'utilisateur peut faire

- Créer une liste pour séparer le travail, la maison et les projets.
- Ajouter une tâche avec une date pour ne pas rater une échéance.
- Modifier une tâche pour corriger un titre, une description ou une date.
- Cocher une tâche terminée pour voir ce qui reste à faire.
- Afficher ou masquer les tâches terminées pour garder une vue claire.
- Supprimer une tâche pour retirer ce qui ne sert plus.

## Parties du projet

- Utiliser le front Vue.js dans `frontend/` pour gérer les listes à l'écran.
- Utiliser le back Spring Boot dans `backend/` pour enregistrer listes et tâches.
- Utiliser PostgreSQL pour garder les données entre deux visites.

Documents de conception à la racine : dictionnaire de données, MCD / MLD / MPD
et maquettes en PDF.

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

# 2. Back-end (port 8080) — identifiants en variables d'environnement,
#    jamais en dur dans le code (voir .env.example)
export DB_URL=jdbc:postgresql://localhost:5432/library
export DB_USERNAME=postgres
export DB_PASSWORD=<mot de passe local>
cd backend
./mvnw spring-boot:run

# 3. Front-end (dans un autre terminal) — appelle l'API sur http://localhost:8080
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

Prototype d'apprentissage full-stack, pas une application de production.
Le périmètre réel : listes + tâches ci-dessus. Les fonctions annoncées au
départ (profils, calendrier avec alarmes, invitations, activités des
enfants) ne sont pas implémentées.
