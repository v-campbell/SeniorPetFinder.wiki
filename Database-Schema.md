### users

| Column          | Data Type | Validations and Notes          |
|-----------------|-----------|--------------------------------|
| id              | integer   | presence (primary key)         |
| email           | string    | presence, uniqueness (indexed) |
| first_name      | string    | presence                       |
| last_name       | string    | presence                       |
| zip_code        | integer   | presence                       |
| password_digest | string    | presence                       |
| session_token   | string    | presence, uniqueness (indexed) |
| created_at      | datetime  | presence                       |
| updated_at      | datetime  | presence                       |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### pets

| Column     | Data Type | Validations and Notes  |
|------------|-----------|------------------------|
| id         | integer   | presence (primary key) |
| Name       | string    | presence               |
| Breed      | string    | presence               |
| Location   | string    | presence               |
| Age        | integer   | presence               |
| Sex        | char      | presence (M or F)      |
| Size       | char      | presence (S, M, L)     |
| About      | text      | presence               |
| source_id  | integer   | presence (foreign_key, indexed)|
| created_at | datetime  | presence               |
| updated_at | datetime  | presence               |

* source_id references sources
* index on source_id

### saved searches

| Column              | Data Type | Validations and Notes           |
|---------------------|-----------|---------------------------------|
| id                  | integer   | presence (primary key)          |
| Name                | string    | presence                        |
| Location Preference | string    | presence                        |
| Size Preference     | char      | presence (S, M, L)              |
| Age Preference      | integer   | presence                        |
| Gender Preference   | char      | presence (M or F)               |
| user_id             | integer   | presence (foreign_key, indexed) |
| created_at          | datetime  | presence                        |
| updated_at          | datetime  | presence                        |

* user_id references sources
* index on user_id

### favorited pets

| Column  | Data Type | Validations and Notes           |
|---------|-----------|---------------------------------|
| id      | integer   | presence (primary key)          |
| user_id | integer   | presence (foreign_key, indexed) |
| pet_id  | integer   | presence (foreign_key, indexed) |
| created_at | datetime  | presence                       |
| updated_at | datetime  | presence                       |

* user_id references users
* pet_id references pets
* index on [:user_id, :pet_id], unique: true

### sources

| Column     | Data Type | Validations and Notes          |
|------------|-----------|--------------------------------|
| id         | integer   | presence (primary key)         |
| Name       | string    | presence                       |
| Address    | string    | presence                       |
| Email      | string    | presence, uniqueness (indexed) |
| created_at | datetime  | presence                       |
| updated_at | datetime  | presence                       |

* index on email, unique: true