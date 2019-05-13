# Frontend Routes
Our components are organized as follows:

* `Root`
  - `App`
    - `NavBar`
      - `AutoComplete`
        - `FormOptions`
        - `LoggedInNavMenuContainer` or `LoggedOutNavMenuContainer`
          - `LoginFormContainer`
          - `SignupFormContainer`
    - (main component goes here)

The following routes, defined in App, will render components nested under the main component:

* `/`
  - `MainPage`
  - `Footer`
* `/spots`
  - `SpotsIndexItem`
  - `MapContainer`
* `/spots/:spot_id`
  - `ReservationForm`
  - `Footer`
* `/profile`
  - `Footer`