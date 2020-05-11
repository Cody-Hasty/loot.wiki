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
| `body` |  |  |
| `recipe_or_item_id` |  |  |
| `date` | date | not null |

**`games`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | string | unique, not null, indexed, primary key |
| `pictures` |  |  |
| `recipes` |  |  |
| `item_ids` |  |  |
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