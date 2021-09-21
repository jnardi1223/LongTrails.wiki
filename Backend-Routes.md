# HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints

### `Session`
* `POST /api/session` - Log in 
* `DELETE /api/session` - Log out 

### `Users` 
* `GET /api/users/:id` - Gets users information and profile 
* `POST /api/users` - Creates new user 
* `PATCH /api/users` - Edits a users profile 

### `Trails` 
* `GET api/trails/:id` - Get a trail 
* `GET api/parks/:park_id/trails` - Gets trails specific to a park 

### `Parks` 
* `GET api/parks/:id` - Get a specific park 

### `Reviews` 
* `GET /api/users/:user_id/reviews` - Get a users review(s)
* `POST /api/reviews` - Create review
* `PATCH /api/reviews/:id` - Edit a review 
* `DELETE /api/reviews/:id` - Delete a review 

### `Photos`

* `GET /api/users/user_id/photos` - Return users photos
* `POST /api/photos` - Upload a new photo 
