
## Frontend Routes

Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /home
  * Search
  * ReviewIndex
    * ReviewIndexItem
      * Comment
      * Toast
  * CreateBeerForm
* /beer/beer_id
  * BeerShow
  * CheckInIndex
  * ReviewIndex
    *ReviewIndexItem
* /brewery/brewery_id
   * BreweryShow
   * ReviewIndex
     * ReviewIndexItem
* /profile/user_id
   * UserShow
    * ReviewIndex
      * ReviewIndexItem