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

***
<br>

**`comments`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `user_id` | string | not null |
| `recipe_or_item_id` | string | not null |
| `body` | text | not null |
| `date` | date | not null |

***
<br>

**`games`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `name` | string | unique, not null |
| `item_ids` | strings | unique |
| `recipes` | strings | optional |
| `pictures` | strings | optional |
| `description` | string | optional |
| `date` | date | not null |

(pictures, recipes, and item_ids are arrays)

***
<br>

**`recipes`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `resulting_item` | string | not null |
| `ingredients` | object | not null |
| `pictures` | strings | optional |
| `description` | text | optional |
| `date` | date | not null |

Ingredients is an object containing key-value pairs:

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `ingredient_item_ids` | strings | not null, unique |
| `ingredient_quantities` | integers | not null |

(pictures, quantities, and item_ids are arrays)

***
<br>

**`items`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `pictures` | strings | optional |
| `description` | text | optional |
| `date` | date | not null |

(pictures is an array)

***