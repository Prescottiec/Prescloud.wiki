Our components are organized as follows:
* Root
  * App
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between `NavBar` and `Footer`.
* `/`
  * `Splash`
  * `SessionForm`
* `/discover`
  * `TrackIndex`
    * `TrackIndexItem`
* `/users/:userId`
  * `ProfileComponent`
* `/tracks/:trackId`
  * `TrackShow`
  * `CommentComponent`
