Database Schema: https://dbdiagram.io/d/SoulVibe-6543d7587d8bbd64655f0a2a

## `Users`

| column name     | data type | details                  |
|-----------------|-----------|--------------------------|
| id              | integer   | not null, primary key    |
| username        | string    | not null, unique         |
| email           | string    | not null, unique         |
| hashedPassword  | string    | not null                 |

## `Journal`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| userId          | integer   | not null, foreign key (Users.id) |
| date            | date      | not null, unique               |
| content         | text      | not null                       |
| mood_emoji      | string    | not null                       |
| mood_scale      | integer   | not null                       |

* `userId` references `Users` table

## `Nutrition`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| userId          | integer   | not null, foreign key (Users.id) |
| date            | date      | not null, unique               |
| meal_type       | string    | not null                       |

* `userId` references `Users` table

## `Exercise`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| userId          | integer   | not null, foreign key (Users.id) |
| date            | date      | not null, unique               |
| exercise_type   | string    | not null                       |
| duration        | integer   | not null                       |
| intensity       | string    | not null                       |

* `userId` references `Users` table

## `Meditation`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| userId          | integer   | not null, foreign key (Users.id) |
| date            | date      | not null, unique               |
| duration        | integer   | not null                       |
| meditation_type | string    | not null                       |

* `userId` references `Users` table

## `Reminders`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| userId          | integer   | not null, foreign key (Users.id) |
| type            | string    | not null                       |
| content         | text      | not null                       |
| scheduled_at    | date      | not null, unique               |

* `userId` references `Users` table