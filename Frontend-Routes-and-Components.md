Component structure:
* Root
  * App
    * Search and Nav Bar
    * Main
      * (frontend routes render main components here)
    * Footer

Frontend routes:
* /
  * splash page (special search box and location options)
* /s
  * SearchContainer
    * FilterBar
    * ListingsIndex
    * ListingsMap
* /listings/new
  * ListingsForm
* /listings/:listingId
  * ListingsShow
    * Reviews
* /users/:userId
  * UsersShow
    * Reviews
