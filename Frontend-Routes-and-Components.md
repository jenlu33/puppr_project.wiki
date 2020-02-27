
Components are organized as follows:

* `Root`
  * `App`
    * `Navbar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Homepage`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/photoFeed`
  * `PhotoIndex`
    * `PhotoIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `PhotoIndex`
    * `PhotoIndexItem`
* `/photos/:photoId`
  * `PhotoShow`
* `/photos/new`
  * `PhotoForm`
* `/photos/:photoId/edit`
  * `PhotoForm`
* `/albums`
  * `AlbumIndex`
* `/albums/:albumId`
  * `AlbumShow`
* `/albums/new`
  * `AlbumForm`
* `/albums/:albumId/edit`
  * `AlbumForm`





