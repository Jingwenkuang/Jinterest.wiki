 Our components are organized as follows: 

* `Root` 
   * `App`
        * `Modal`
        * `NavBar`
        * (main components in here)

The following routes, defined in `App`, will render components after `NavBar`.

* `/`
    * `Discover feed`
    * `PinIndex`
        * `PinIndexItem`
* `/login`
    * `SessionForm`
* `/signup`
    * `NewUserForm`
* `/users/:userId`
    * `ProfileComponent`
    * `BoardIndex`
        * `BoardShow`
    * `PinIndex`
        * `PinIndexItem`
* `/boards/new`
    * `Modal`
    * `BoardForm`
* `/boards/:boardId`
    * `BoardShow`
* `/boards/:boardId/edit`
    * `Modal`
    * `BoardForm`
* `/pins/new`
    * `PinForm`
* `/pins/:pinId`
    * `PinShow`
* `/pins/:pinId/edit`
    * `Modal`
    * `PinForm`
