### users
| Column          | Data Type | Validations and Notes          |
|-----------------|-----------|--------------------------------|
| `id`              | integer   | not null (primary key)         |
| `first_name`      | string    | not null                       |
| `last_name`       | string    | not null                       |
| `username`           | string    | not null, uniqueness (indexed) |
| `email`           | string    | not null, uniqueness (indexed) |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* index on `username`, unique: true
* index on `email`, unique: true

### pets

| Column     | Data Type | Validations and Notes  |
|------------|-----------|------------------------|
| `id`         | integer   | not null (primary key) |
| `name`       | string    | not null               |
| `type`      | string    | not null               |
| `breed`      | string    | not null               |
| `age`        | integer   | not null               |
| `sex`        | char      | not null (M or F)      |
| `size`       | char      | not null (S, M, L)     |
| `about`      | text      | not null               |
| `adopted_by`      | integer      |                |
| created_at | datetime  | not null               |
| updated_at | datetime  | not null               |
* `adopted_by` will point to an `owner_id` if pet gets adopted 

### favorites (favorited pets)

| Column  | Data Type | Validations and Notes           |
|---------|-----------|---------------------------------|
| `id`      | integer   | not null (primary key)          |
| `user_id` | integer   | not null (foreign_key, indexed) |
| `pet_id`  | integer   | not null (foreign_key, indexed) |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |

* `user_id` references users
* `pet_id` references pets
* index on [`:user_id`, `:pet_id`], unique: true