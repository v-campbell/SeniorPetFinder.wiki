# Backend Routes
## HTML
* `GET /` `StaticPagesController#root `
## API Endpoints
### `users`
* `GET` `/api/users` - will I need this? I don't believe I will. Hm.
* `POST` `/api/users` - sign up
### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out
### `pets`
* `GET` `/api/pets` - returns relevant pets (filtered by data/params) I also don't think I'll need this. Hm.
* `GET` `/api/pets/:id` - returns a pet
* `POST` `/api/pets` - creates a pet. Should I have this? Should I let the user put a pet up for adoption? :( This would mean I would also need a PATCH/DELETE pet. "Sounds complicated" - Ryan Mapa
### `favorites`
* `POST` `/api/pets/:pet_id/favorites` - favorite a pet
* `DELETE` `/api/chirps/:chirp_id/favorites` - unfavorite a pet