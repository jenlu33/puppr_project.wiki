## `users`
|   **Column Name**   | **Data Type** |          **Details**          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `albums`
| **Column Name** | **Data Type** |        **Details**        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references user

## `photos`
| **Column Name** | **Data Type** |        **Details**        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| album_id    | integer   | not null, foreign key |
| title       | string    | not null              |
| caption     | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references user
* `album_id` references album

## `comments`
| **Column Name** | **Data Type** |        **Details**        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| photo_id    | integer   | not null, foreign key |
| body        | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references user
* `photo_id` references photo

## `tags`
| **Column Name** | **Data Type** |        **Details**        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not null, primary key |
| photo_id    | integer   | not null, foreign key |
| title       | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `photo_id` references photo