## Functional Component Hierarchy
* Root
 * App
   * NavBar
   * Sidebar (while logged in)
   * MainPage
## NavBar 
* NavBar
  * Components 
    * SessionButtonsContainer + SessionButtons
    * SessionFormContainer + SessionForm
      * Route: /#/login
      * State: errors.login

## SideBar (Shows the current user's shelves)
* SideBar 
  * Components 
    * ShelfListContainer 
      * state: shelves 
      * ShelfList 
        * ShelfListItem
## Session & Signup (Main page has both)
* Components 
  * SignupFormContainer + SignupForm
    * Route: /#/signup
    * State: errors.signup
![Imgur](https://i.imgur.com/dBtuW4F.png)

## Book List Display (search results, on dashboard while logged in, viewing shelf while logged in)
* routes: '/', '/search', '/shelf/id'
* Components 
   * BookListContainer 
     * state: books
     * BookList 
       * BookListItem

## Book 
* Components
  * BookDetailContainer 
    * BookDetail (Should include all reviews)(best way?)
      * state: book: { ...details, reviews: { 1: {}...} 