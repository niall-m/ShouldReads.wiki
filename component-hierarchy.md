# React Component Hierarchy
## Functional Component Hierarchy

* Root
  * App
* * * NavBar
* * * MainPage
* * * Footer

## NavBar

* NavBar
Components:
SessionButtonsContainer + SessionButtons
State: session
Note: All other components are rendered inside of MainPage

## Books

BooksIndexContainer + BooksIndex

Route: /#/dashboard
State: books, users
Components:
BooksIndexItem
State: books[:id], users[:id], ui
ProfileIndexContainer + BookIndex

Route: /#/users/:userId
State: books, users
Components:
BooksIndexItem
State: books[:id], users[:id], ui
BooksShowContainer + BooksShow


SessionFormContainer + SessionForm
Route: /#/login and /#/signup
State: errors.login
UsersSearch

UserSearchIndexContainer + UserSearchIndex
Route: /#/
State: ui
Components:
UserSearchIndexItem
State: none (will be made with separate ajax)