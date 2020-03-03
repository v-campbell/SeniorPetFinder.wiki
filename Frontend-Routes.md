Our components are organized as follows:

* Root
  * `App`
     * `NavBar`
     * `Main`
     * `Footer`
The following routes, defined in App, will render components between `NavBar` and `Footer`.

* /
  * `Splash`
* /login
  * `SessionForm`
* /signup
  * `SessionForm`
* /pets
  * `PetsIndex`
    * `PetsIndexItem`
* /pets/:id
  * `PetsShow`
    * `Photos`
    * Info (`name`, `breed`, `location`, `age`, `sex`, `size`)
    * `About`
* /users/:userId
   * `UserShow`
      * `Adopted` (pets)
      * `Favorited` (pets)