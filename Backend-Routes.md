## HTML
* `GET / ` - `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the user information for the user selected
* `POST /api/users` - sign up

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `listings`
* `GET /api/listings` - returns filtered listings (via `data`/`params`)
* `GET /api/listings/:id` - returns a listing
* `POST /api/listings` - creates a new listing
* `PATCH /api/listings/:id` - edit a listing
* `DELETE /api/listings/:id` - delete a listing

### `reservations`
* `POST /api/reservations` - creates a new reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservation/:id` - delete a reservation

### `reviews`
* `POST /api/reviews` - creates a new reviews
* `PATCH /api/reviews/:id` - edit a reviews
* `DELETE /api/reviews/:id` - delete a reviews