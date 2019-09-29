# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### users
* `GET /api/users` - returns user information for their profiles
* `POST /api/users` - sign up

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### prints
* `GET /api/prints` returns prints (filtered by `data`/`params`)
* `GET /api/prints/:id` returns print
* `POST /api/prints` - creates print
* `PATCH /api/prints/:id` - edit print
* `DELETE /api/prints/:id` - remove print

### collections
* `GET /api/collections` - returns collections (filtered by `data`/`params`)
* `GET /api/collections/:id` - return a collection
* `POST /api/prints/:print_id/collection` - collect a print
* `DELETE /api/prints/:print_id/collection` - remove a print

### likes
* `POST /api/prints/:print_id/likes` - like a print
* `DELETE /api/prints/:print_id/likes` - unlike a print
