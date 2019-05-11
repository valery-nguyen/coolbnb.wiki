# Frontend Routes
Our components are organized as follows:

* `Root`
  - `App`
    - `Header`
      - `HeaderSearchForm`
        - `FormOptions`
    - (main component goes here)

The following routes, defined in App, will render components nested under the main component:

* `/`
  - `Splash`
* `/login`
  - `SessionForm`
* `/signup`
  - `SessionForm`
* `/spots`
  - `SpotsIndex`
  - `SpotsIndexItem`
* `/spots/:spot_id`
  - `SpotItem`
  - `BookingForm`
* `/users/:user_id`
  - `UserBookings`