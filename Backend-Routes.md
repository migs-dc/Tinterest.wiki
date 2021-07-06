## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints - 

### `users`
* `POST /api/users` - create a new user (sign up)
* `GET /api/users` - returns user information and users boards

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `pins`
* `GET /api/pins` - returns pins (according to `params`)
* `GET /api/pins/:id` - returns pin
* `POST /api/pins` - create pin
* `PATCH /api/pins/:id` - edit pin
* `DELETE /api/chirps/:id` - remove a pin

## `board`
* `GET /api/boards` - returns boards (according to `params`)
* `GET /api/boards/:id` - returns board
* `POST /api/boards` - create board
* `PATCH /api/boards/:id` - edit board
* `DELETE /api/chirps/:id` - remove a board

## `user_pins`
* `POST /api/saves` - save a pin
* `DELETE /api/saves/:id` - delete a pin from saved board

## `follows`
* `POST api/users/:user_id/follows` - follow a user
* `POST api/boards/:board_id/follows` - follow a board
* `DELETE api/follows/:id` - unfollow a user or a board