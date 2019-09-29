# Frontend Routes

## Component Organization:
* `App` 
  * `Navbar`
  * (main component)
  * `Footer`

## Main Components defined in `App` 
####(Rendered between `NavBar` and `Footer`
* `/`
  * `Splash`
* `/login`
  * `/SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `ChirpIndex`
    - `ChirpIndexItem`
* `/users/:userId`
  * `Profile Component`
  * `Collections Component`
    - `Collections Index`
  * `Prints`
    - `Prints Index`
  * `Likes`
    - `Likes Index`
* `/prints/new`
    - `PrintForm`
* `/prints/:print_id`
    - `PrintShow`
* `/prints/:print_id/edit`
    - `PrintForm`