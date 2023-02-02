# Postgres Database Schema

### `users`

| Column Name        | data type   | details
| -----------        | ----------- | -----------------
| `id `              | bigint      | not null, primary key
| `username`         | string      | not null, unique, indexed
| `email`            | string      | not null, unique, indexed
| `password_digest`  | string      | not null
| `session_token`    | string      | not null, unique, indexed
| `created_at`       | datetime    | not null
| `updated_at`       | datetime    | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reservations`
* `has_many reviews`


### `listings`

| Column Name        | data type   | details
| -----------        | ----------- | -----------------
| `id `              | bigint      | not null, primary key
| `title`            | string      | not null, unique, indexed
| `lister_id`        | bigint      | not null, indexed, foreign key
| `description`      | text        | not null
| `address`          | text        | not null
| `longitude`        | float       | not null
| `latitude`         | float       | not null
| `created_at`       | datetime    | not null
| `updated_at`       | datetime    | not null

* index on `title, unique: true`
* `lister_id` referenes `users`
* index on `lister_id`
* `belongs_to lister`
* `has_many images`
* `has_many reviews`


### `images`
* via AWS storage


### `reservations`
| Column Name        | data type   | details
| -----------        | ----------- | -----------------
| `id `              | bigint      | not null, primary key
| `listing_id`       | bigint      | not null, indexed, foreign key
| `user_id`          | bigint      | not null, indexed, foreign key
| `start_date`       | datetime    | not null
| `end_date`         | datetime    | not null
| `created_at`       | datetime    | not null
| `updated_at`       | datetime    | not null

* `listing_id` references `listings`
* index on `listing_id`
* `belongs_to a listing`
* `user_id` references `users`
* index on `user_id`
* `belongs_to a user`


### `reviews`
| Column Name            | data type   | details
| -----------            | ----------- | -----------------
| `id `                  | bigint      | not null, primary key
| `listing_id`           | bigint      | not null, indexed, foreign key
| `user_id`              | bigint      | not null, indexed, foreign key
| `cleanliness_rating`   | integer     | not null
| `communication_rating` | integer     | not null
| `check-in_rating`      | integer     | not null
| `accuracy_rating`      | integer     | not null
| `location_rating`      | integer     | not null
| `value_rating`         | integer     | not null
| `body`                 | text        | not null
| `created_at`           | datetime    | not null
| `updated_at`          | datetime    | not null

* `listing_id` references `listings`
* index on `listing_id`
* `user_id` references `users`
* index on `user_id`
* `belongs_to a listing`
* `belongs_to a reviewer`
* unique composite index on `[listing_id, user_id]`
