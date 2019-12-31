# API Endpoints
### session
- `POST /api/session` - sign in
- `DELETE /api/session` - sign out

### users
- `POST /api/users` - sign up
- `GET /api/users/:id` - single user info
- `PATCH /api/users/:id` - user info edit

### collections
- `GET /api/collections` - collections index
- `GET /api/collections` - filtered collections index
- `POST /api/collections` - creating a collection
- `GET /api/collections/:id` - a collection info
- `PATCH /api/collections/:id` - edit a collection
- `DELETE /api/collections/:id` - remove a collection

### items
- `GET /api/items` - items index
- `POST /api/items` - creating an item
- `GET /api/items/:id` - an item info
- `PATCH /api/items/:id` - edit an item
- `DELETE /api/items/:id` - remove an item