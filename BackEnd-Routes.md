### HTML Endpoint
***
*  `GET /`-> static page

## API Endpoints
### users
* `POST /api/users` -> create new user

### session

* `POST /api/session` -> log In

* `DELETE /api/session` -> log Out

### books

* `GET /api/books` -> returns a list of books

* `GET /api/books/book_id` -> return an individual book

### wishlist
* `GET /api/user_id/wishlist/` -> returns user's wishlist
* `DELETE /api/user_id/wishlist/book_id` -> remove a book from user's wishlist
* `POST /api/user_id/wishlist/book_id` -> add a book to a users wishlist

### readlist
* `GET /api/user_id/readlist/` -> returns user's read list
* `DELETE /api/user_id/readlist/book_id` -> removes book from user's read list
* `POST /api/user_id/readlist/book_id` -> adds books to user's read list 