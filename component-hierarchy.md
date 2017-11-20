# React Component Hierarchy
## Functional Component Hierarchy

* Root
  * App
    * NavBar
    * MainPage
    * Footer

## NavBar

* NavBar
  * Components:
    * SessionButtonsContainer + SessionButtons
    * State: session
    * Note: All other components are rendered inside of MainPage

## Books

* BooksIndexContainer + BooksIndex
  * Route: /#/dashboard
  * State: books, users
  * Components:
    * BooksIndexItem
    * State: books[:id], users[:id], ui

* ProfileIndexContainer + BookIndex
  * Route: /#/users/:userId
  * State: books, users
  * Components:
    * BooksIndexItem
    * State: books[:id], users[:id], ui
    * BooksShowContainer + BooksShow

## Session
* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login


## Bonus
### BookSearch

* BookSearchIndexContainer + BookSearchIndex
  * Route: /#/
  * State: ui
  * Components:
    * BookSearchIndexItem
    * State: none (will be made with separate ajax)