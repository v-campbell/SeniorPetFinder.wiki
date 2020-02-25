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