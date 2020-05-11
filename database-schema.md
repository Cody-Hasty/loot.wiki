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
| `user_id` |  |  |
| `recipe_or_item_id` |  |  |
| `body` |  |  |
| `date` | date | not null |

**`games`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `item_ids` |  |  |
| `pictures` |  |  |
| `recipes` |  |  |
| `desc` |  |  |
| `date` | date | not null |

**`recipes`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `picture` |  |  |
| `desc` |  |  |
| `item_ids` |  |  |
| `date` | date | not null |

**`items`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `picture` |  |  |
| `desc` |  |  |
| `date` | date | not null |

***