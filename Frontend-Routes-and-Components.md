* `Root`
     * `App`
          * `Navbar`
          *  Main component of the application goes here
          * `Footer`

The following routes will be defined in `App` and rendered between `NavBar` and `Footer`

* `/`
     * `Splash`
* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`
* `/users/:userId`
     * `ProfileComponent`
     * `UserShow`
* `/photos`
     * `PhotoIndex`
* `/photos/new`
     * `PhotoForm`
* `/photos/:photoId`
     *  `PhotoShow`
* `/photos/:photoId/edit`
     *  `PhotoForm`
* `/albums`
     * `AlbumIndex`
* `/albums/new`
     * `AlbumForm`
* `/albums/:albumId`
     *  `AlbumShow`
* `/albums/:albumId/edit`
     *  `AlbumForm`
