## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/user` -returns the user information of boards, pins and for the User Search feature
* `POST /api/user` -sign up
### `session`
* `POST /api/session` -log in 
* `DELETE /api/session` -log out 
### `boards`
* `GET /api/users/:user_id/boards` -return relevant boards
* `GET /api/users/:user_id/boards/:id` -return a board 
* `POST /api/boards` -create new board 
* `PATCH /api/boards/:id` -edit a board 
* `DELETE /api/boards/:id` -delete a board and its dependents
### `pins`
* `GET /api/pins` -return relevant pins
* `GET /api/pins/:id` -return a pin 
* `POST /api/pins` -create new pin 
* `PATCH /api/pins/:id` -edit a pin 
* `DELETE /api/pins/:id` -delete a pin
### `follows`
* `POST /api/follows` -follow board or user
* `DELETE /api/follows/:followableId` -unfollow board or user 
