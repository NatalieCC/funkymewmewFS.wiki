## HTML
* `GET / StaticPagesController#root`
## API Endpoints
## `users`
* `GET /api/users/:id` - return user information with user's boards/pins
* `POST /api/users` - sign up 
* `PATCH /api/users/:id` - edit user info

## `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 
## `boards`
* `GET /api/users/:user_id/boards` - return relevant boards
* `GET /api/boards/:id` - returns one board (should i delete this?)
* `POST /api/boards` - create new board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - delete a board
## `pins`
* `GET /api/pins` - return all pins 
* `GET /api/pins/:id` - return a pin
* `POST /api/pins` - create new pin
* `PATCH /api/pins/:id` - edit a pin
* `DELETE /api/pins/:id` - delete a pin
## `follows`(might do later)
* POST 
* DELETE 