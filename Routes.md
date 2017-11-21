# Routes

## HTML
* `GET / StatePagesController#root`

## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users`

### `session`
* `POST /api/session`
* `DELETE /api/session`

### `restaurants`
* `GET /api/restaurants`
* `GET /api/restaurants/:id`
* `POST /api/restaurants/`
* `PATCH /api/restaurants/:id`

### `reviews`
* `GET /api/reviews/:id`
* `GET /api/restaurants/:id/reviews`
* `POST /api/restaurants/:id/reviews`
* `PATCH /api/reviews/:id`
* `DELETE /api/reviews/:id`

### `reservations`
* `GET /api/users/:id/reservations`
* `POST /api/restaurants/:id/reservations`
* `PATCH /api/reservations/:id`
* `DELETE /api/reservations/:id`

### `favorites`
* `GET /api/restaurants/:id/favorites`
* `POST /api/restaurants/:id/favorites`
* `DELETE /api/favorites/:id`

## Frontend Routes
* `/login`
* `/signup`
* `/restaurants/`
* `/restaurants/:id`
* `/restaurants/reviews`
* `/reviews/:id`
* `/users/:id/reservations`