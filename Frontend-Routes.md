 Our components are organized as follows: 

* `Root` 
   * `App`
        * `NavBar`
        * (main components in here)
        * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
    * `Discover feed`
* `/login`
    * `SessionForm`
* `/signup`
    * `NewUserForm`
* `/feed`
    * `PinIndex`
        * `PinIndexItem`
* `/users/:userId`
    * `ProfileComponent`
    * `BoardIndex`
        * `BoardShow`
    * `PinIndex`
        * `PinIndexItem`
* `/boards/new`
    * `BoardForm`
* `/boards/:boardId`
    * `BoardShow`
* `/boards/:boardId/edit`
    * `BoardForm`
* `/pins/new`
    * `PinForm`
* `/pins/:pinId`
    * `PinShow`
* `/pins/:pinId/edit`
    * `PinForm`
