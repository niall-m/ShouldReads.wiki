# ****Routes

HTML

* GET / StaticPagesController#root

Session

* POST /api/session - log in
* DELETE /api/session - log out

Frontend Routes 

* GET /users/:userId - user profile
* GET /books/:bookId - show book, book profile page

API Endpoints

* GET /api/users - returns the user information for the User profile
* POST /api/users - sign up

Books

* GET /api/books - returns relevant books (filtered by data/params)
* GET /api/books/:id - returns book
* POST /api/reviews - creates a review
* PATCH /api/reviews/:id - edit a review
* DELETE /api/reviews/:id - remove a review