Welcome to the BeTappd wiki!

# Database Schema


###  Users


| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null,                 |
| last_name       | string    | not null,                 |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on session_token, unique: true

### Beer

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| style       | string    | not null              |
| Brewery_id  | integer   | not null              |
| abv         | integer   | not null              |
| ibu         | integer   | not null              |
| rating      | integer   | not null              |
| description | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on name


## Reviews

| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| author_id        | integer   | not null, indexed, foreign key |
| beer_id          | integer   | not null, indexed, foreign key |
| rating           | decimal   | not null                       |
| body             | text      | not null                       |  
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* index on author_id
* index on beer_id

## Comments 

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| author_id     | integer   | not null, indexed, foreign key |
| review_id     | integer   | not null, indexed, foreign key |
| body          | text      | not null, indexed              |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on user_id
* index on beer_id
* index on body



## Toasts(Likes)

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| author_id     | integer   | not null, indexed, foreign key |
| review_id     | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on author_id 
* index on review_id 

## Brewery

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| Name          | string    | not null                       |
| address       | string    | not n                          |
| description   | text      | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

