## HTML
* `GET /` `StaticPagesController#root `
## API Endpoints
### `users`
* `GET` `/api/users/:id` - user's show page
* `POST` `/api/users` - sign up
### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out
### `pets`
* `GET` `/api/pets` - returns all pets
* `GET` `/api/pets/:id` - returns a pet
* `POST` `/api/pets/:pet_id/adoption` - adopts/unadopts a pet
### `favorites`
* `POST` `/api/pets/:pet_id/favorites` - favorite a pet
* `DELETE` `/api/pets/:pet_id/favorites` - unfavorite a pet