## Functional Component Hierarchy
* Root
 * App
   * NavBar
   * Sidebar (while logged in)
   * MainPage
## NavBar 
* NavBar
  * Components 
    * `SessionButtonsContainer` + `SessionButtons`
    * `SessionFormContainer` + `SessionForm`
      * Route: `/#/login`
      * State: `errors.login`

## SideBar (Shows the current user's shelves)
* `SideBar` 
  * Components 
    * `ShelfIndexContainer` 
      * state: shelves 
      * `ShelfIndex` 
        * `ShelfIndexItem`
## Session & Signup (Main page has both)
* Components 
  * `SignupFormContainer` + `SignupForm`
    * Route: `/#/signup`
    * State: `errors.signup`
![Imgur](https://i.imgur.com/dBtuW4F.png)

## Book Index Display (search results, on dashboard while logged in, viewing shelf while logged in)
* routes: `/#/`, `/search`, `/shelf/id`
* Components 
   * `BookIndexContainer` 
     * state: books
     * `BookIndex`
       * `BookIndexItem`
![Imgur](https://i.imgur.com/I0FlRMv.png)
## Book 
* Components
  * `BookDetailContainer` 
    * `BookDetail` (Include reviews?)(best way?)
      * state: book: { ...details, reviews: { 1: {}...} 
(SHOULD REVIEWS BE THEIR OWN ENTITY?)
  * `ReviewIndexContainer`
    * `ReviewIndexItem`
      * state: reviews
![Imgur](https://i.imgur.com/t8hyxUi.png)
## BookSearch (lower prio for now)
* `BookSearchIndexContainer`
  * `BookSearchIndex`
  * Route: /#/
  * State: ui
  * Components:
    * `BookSearchIndexItem`
