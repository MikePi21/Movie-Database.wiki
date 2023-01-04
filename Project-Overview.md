Describe structure and models for entire application.

- Endpoints
	- Models
- ER diagram - database schema
- ER diagram - controllers, services, methods

# Task

Build CMS (Content Management System) for movies. It should be possible to store movies in a database and do all the necessary operations with them. Also it should be possible to search for movies by author or other information, like name. And filter/sort them by their attributes.

# Architecture - Document Structure

## Define Entities

```mermaid
erDiagram
    User {
      varchar username
      varchar password
    }
```

## Define Endpoints

| Endpoint | Description |
| -------- | ----------- |
| GET /users         |            Get me all users |

## Define Models and Structure for Endpoints

```mermaid
classDiagram
class CreateUserCommand {
	string username
	password name
}
```

## Define Services and It's Methods

```mermaid
classDiagram
    class UserService {
      string create(CreateUserCommand command)
    }
```

# Project Solution

## Entities

- Movie
	- Id - Guid, PrimaryKey
	- Name - varchar, notNull, unique
	- Description - text, notNull, max 2500
	- ReleasedAt - timestamp, notNull
	- CreatedAt - timestamp, notNull
	- UpdatedAt - timestamp, notNull
	- DeletedAt - timestamp, notNull
- Genre
	- Id - Guid, PrimaryKey
	- Name - varchar, unique
	- CreatedAt - timestamp, notNull
	- UpdatedAt - timestamp, notNull
	- DeletedAt - timestamp, notNull
- MovieGenre
	- MovieId - Guid, PrimaryKey
	- GenreId - Guid, PrimaryKey
- MovieActor
	- MovieId - Guid, PrimaryKey
	- ActorId - Guid, PrimaryKey
	- isMainActor - bool, notNull
- User
	- Id - Guid, PrimaryKey
	- NickName - varchar, notNull, unique
	- Password - varchar, notNull
	- CreatedAt - timestamp, notNull
	- UpdatedAt - timestamp, notNull
	- DeletedAt - timestamp, notNull
- Actor
	- Id - Guid,PrimaryKey
	- FirstName - varchar,notNull
	- LastName - varchar, notNull
	- BirthAt - timestamp, notNull
	- CreatedAt - timestamp, notNull
	- UpdatedAt - timestamp, notNull
	- DeletedAt - timestamp, notNull

## API Endpoints

### Movies

CRUD Operations

| Endpoint           | Description         | Request               | Response |
| ------------------ | ------------------- | ------------------ | -------- |
| GET /movies        | Returns all movies  |                    | Movie[]         |
| GET /movies/:id    | Returns movie by id |                    |  Movie        |
| POST /movies       | Creates new movie   | MovieCreateCommand |    Movie      |
| PUT /movies        | Update new movie    | MovieUpdateCommand |  Movie        |
| DELETE /movies/:id | Removes movie by id |                    |  void        |

Custom Operations

[[What is query parameters?]]

| Endpoint                            | Description                          | Request      | Response |
| ----------------------------------- | ------------------------------------ | ------------ | -------- |
| GET /movies?generIds=1&actorIds=1,2 | Supports filtering by geners, actors | Query Params | Movie[]  |

#### Movie

- Guid Id
- string Name
- string Description
- int ReleasedAt
- Actor[] Actors // [[What is eager loading / lazy loading?]]
- Genre[] Genres

#### MovieUpdateCommand

- int Id
- string Name
- string Description
- int ReleasedAt
- Guid[] ActorIds
- Guid[] GenreIds
