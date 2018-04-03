# DecentReads Routes
## API Endpoints
### `users `
* `GET /api/users` - returns the user information and shelves 
* `POST /api/users` - sign up 
### `session` 
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 
### `books` 
* `GET /api/books` - returns relevant books (featured books for not-logged-in front page?) 
* `GET /api/books/:id` - returns specified book
* `POST /api/books` - adds a book to the database 
* `PATCH /api/books/:id` - changes book information if originally submitted by current user 
### `reviews` 
* `GET /api/books/:book_id/reviews` - returns reviews for specified book 
* `POST /api/books/:book_id/reviews` - creates a review for specified book 
* `PATCH /api/reviews/:id` - edit a review if authored by current user 
* `DELETE /api/reviews/:id` -remove a review if authored by current user
### `shelves`
* `GET /api/shelves/:id` - returns specified shelf
* `GET /api/users/:user_id/shelves` - returns specified user's shelves 
* `POST /api/users/:user_id/shelves` - create a shelf under current user
* `PATCH /api/shelves/:id` - change the name of specified shelf 
* `DELETE /api/shelves/:id` - delete a shelf 
### `shelvings` (joins)
* `POST /api/shelvings` - add a book to a shelf 
* `DELETE /api/shelvings/:id` - remove a book from a shelf
## Frontend Routes 
* `/login` 
* `/signup`
* `/users/:userId` - user profiles
* `/books/:bookId` - game details and accompanying reviews 
* `/shelves/new` - new shelf
* `/shelves/:shelfId` - shelf