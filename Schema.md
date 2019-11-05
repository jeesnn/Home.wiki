# **users**

| `column name`     | `data type` | `details`                 |
|-------------------|-------------|---------------------------|
| id                | integer     | not null, primary key     |
| username          | string      | not null, indexed, unique |
| email             | string      | not null, indexed, unique |
| first_name        | string      | not null, indexed, unique |
| last_name         | string      | not null, indexed, unique |
| password digest   | string      | not null                  |
| session_token     | string      | not null, indexed, unique |
| created at        | datetime    | not null                  |
| updated at        | datetime    | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# **shoes**

| `column name`     | `data type` | `details`                 |
|-------------------|-------------|---------------------------|
| id                | integer     | not null, primary key     |
| gender            | string      | not null                  |
| style             | string      | not null                  |
| hue               | string      | not null                  |
| size              | integer     | not null                  |
| price             | integer     | not null                  |
| created at        | datetime    | not null                  |
| updated at        | datetime    | not null                  |

# **accessories**

| `column name`     | `data type` | `details`                 |
|-------------------|-------------|---------------------------|
| id                | integer     | not null, primary key     |
| gender            | string      | not null                  |
| accessory         | string      | not null                  |
| hue               | string      | not null                  |
| size              | integer     | not null                  |
| price             | integer     | not null                  |
| created at        | datetime    | not null                  |
| updated at        | datetime    | not null                  |

# **materials**

| `column name`              | `data type` | `details`                 |
|----------------------------|-------------|---------------------------|
| id                         | integer     | not null, primary key     |
| material_name              | string      | not null                  |
| material_grade             | integer     | not null                  |
| texture                    | string      | not null                  |
| sustainability_impact_score| integer     | not null                  |
| created at                 | datetime    | not null                  |
| updated at                 | datetime    | not null                  |

# **carts**

| `column name`     | `data type` | `details`                 |
|-------------------|-------------|---------------------------|
| id                | integer     | not null, primary key     |
| user_id           | integer     | not null, indexed, unique |
| status            | string      | not null, indexed, unique |
| created at        | datetime    | not null                  |
| updated at        | datetime    | not null                  |

* index on user_id, unique: true

# **cart_items**

| `column name`     | `data type` | `details`                 |
|-------------------|-------------|---------------------------|
| id                | integer     | not null, primary key     |
| cart_id           | integer     | not null, indexed, unique |
| item_id           | integer     | not null, indexed, unique |
| quantity          | integer     | not null                  |
| created at        | datetime    | not null                  |
| updated at        | datetime    | not null                  |

* index on cart_id, unique: true
* index on item_id, unique: true


