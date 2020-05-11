# Loot MERN Stack Schema
***
**`users`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `email` | string | unique, not null |
| `username` | string | not null |
| `password` | string | not null |
| `date` | date | not null |

**`comments`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `user_id` | string | not null |
| `recipe_or_item_id` | string | not null |
| `body` | text | not null |
| `date` | date | not null |

**`games`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `item_ids` |  |  |
| `recipes` |  |  |
| `pictures` |  |  |
| `description` |  |  |
| `date` | date | not null |

(pictures, recipes, and item_ids are arrays)

**`recipes`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `item_ids` |  |  |
| `pictures` |  |  |
| `description` |  |  |
| `date` | date | not null |

(pictures and item_ids are arrays)

**`items`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `pictures` |  |  |
| `description` |  |  |
| `date` | date | not null |

(pictures is an array)

***