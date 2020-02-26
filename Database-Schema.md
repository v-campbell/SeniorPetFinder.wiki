### users
| Column          | Data Type | Validations and Notes          |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null (primary key)         |
| first_name      | string    | not null                       |
| last_name       | string    | not null                       |
| email           | string    | not null, uniqueness (indexed) |
| zip_code        | integer   | not null                       |
| password_digest | string    | not null                       |
| session_token   | string    | not null, uniqueness (indexed) |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

### pets

| Column     | Data Type | Validations and Notes  |
|------------|-----------|------------------------|
| id         | integer   | not null (primary key) |
| Name       | string    | not null               |
| Breed      | string    | not null               |
| Location   | string    | not null               |
| Age        | integer   | not null               |
| Sex        | char      | not null (M or F)      |
| Size       | char      | not null (S, M, L)     |
| About      | text      | not null               |
| source_id  | integer   | not null (foreign_key, indexed)|
| created_at | datetime  | not null               |
| updated_at | datetime  | not null               |

* `source_id` references sources
* index on `source_id`

### saved searches

| Column              | Data Type | Validations and Notes           |
|---------------------|-----------|---------------------------------|
| id                  | integer   | not null (primary key)          |
| Name                | string    | not null                        |
| Location Preference | string    | not null                        |
| Size Preference     | char      | not null (S, M, L)              |
| Age Preference      | integer   | not null                        |
| Gender Preference   | char      | not null (M or F)               |
| user_id             | integer   | not null (foreign_key, indexed) |
| created_at          | datetime  | not null                        |
| updated_at          | datetime  | not null                        |

* `user_id` references sources
* index on `user_id`

### favorited pets

| Column  | Data Type | Validations and Notes           |
|---------|-----------|---------------------------------|
| id      | integer   | not null (primary key)          |
| user_id | integer   | not null (foreign_key, indexed) |
| pet_id  | integer   | not null (foreign_key, indexed) |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |

* `user_id` references users
* `pet_id` references pets
* index on [`:user_id`, `:pet_id`], unique: true

### sources

| Column     | Data Type | Validations and Notes          |
|------------|-----------|--------------------------------|
| id         | integer   | not null (primary key)         |
| name       | string    | not null                       |
| address    | string    | not null                       |
| email      | string    | not null, uniqueness (indexed) |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |

* index on `email`, unique: true