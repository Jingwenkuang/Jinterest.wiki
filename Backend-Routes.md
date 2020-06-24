## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` -returns the user information of boards, pins and for the User Search feature
* `POST /api/users` -create user: sign up
* `PATCH /api/users/:id` -edit user: edit profile
### `session`
* `POST /api/session` -create session: log in 
* `DELETE /api/session` -delete session: log out 
### `boards`
* `GET /api/boards/:id` -return relevant board
* `POST /api/boards` -create new board
* `PATCH /api/boards` -edit a board 
* `DELETE /api/boards/:id` -delete a board

### `pins`
* `GET /api/pins` -return relevant pins
* `GET /api/pins/:id` -return a pin 
* `POST /api/pins` -create new pin 
* `PATCH /api/pins/:id` -edit a pin 
* `DELETE /api/pins/:id` -delete a pin
### `follows`
* `POST /api/follows` -follow board or user
* `DELETE /api/follows/:followableId` -unfollow board or user 
