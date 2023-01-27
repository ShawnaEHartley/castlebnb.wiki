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
* `has_many listings`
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
* `lister_id` referenes `user_id`
* index on `lister_id`
* `belongs_to lister`
* `has_many images`
* `has_many reviews`


### `images`
| Column Name        | data type   | details
| -----------        | ----------- | -----------------
| `id `              | bigint      | not null, primary key
| `url`              | string      | not null, unique, indexed
| `listing_id`       | bigint      | not null, indexed, foreign key
| `created_at`       | datetime    | not null
| `updated_at`       | datetime    | not null

* index on `url, unique: true`
* `listing_id` references `listing_id`
* index on `listing_id`
* `belongs_to a listing`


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

* `listing_id` references `listing_id`
* index on `listing_id`
* `user_id` references `user_id`
* index on `user_id`
* `belongs_to a user`

### `reviews`
| Column Name        | data type   | details
| -----------        | ----------- | -----------------
| `id `              | bigint      | not null, primary key
| `listing_id`       | bigint      | not null, indexed, foreign key
| `user_id`          | bigint      | not null, indexed, foreign key
| `rating`           | integer     | not null
| `body`             | text        | not null
| `created_at`       | datetime    | not null
| `updated_at`       | datetime    | not null

* `listing_id` references `listing_id`
* index on `listing_id`
* `user_id` references `user_id`
* index on `user_id`
* `belongs_to a listing`
* `belongs_to a reviewer`
