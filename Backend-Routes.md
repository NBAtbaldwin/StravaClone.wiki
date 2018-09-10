# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for miniProfileComponent and ProfileComponent
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `activities`
+ `GET /api/activities` - returns all activities
+ `GET /api/activities/:id` - returns a single activity
+ `POST /api/activities` - creates an activity
+ `PATCH /api/activities/:id` - edits an activity
+ `DELETE /api/activities/:id` - remove an activity

### `routes`
+ `GET /api/routes` - returns all routes
+ `GET /api/routes/:id` - returns a single route
+ `POST /api/routes` - creates an route
+ `PATCH /api/routes/:id` - edits an route
+ `DELETE /api/routes/:id` - remove an route

### `images`
+ `GET /api/images/:id` - returns a single image
+ `POST /api/images` - creates an image