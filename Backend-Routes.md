# Backend Routes

## HTML
* `GET /` `StaticPagesController#root` (INDEX.JS?!?)
## API Endpoints

### `users`
* `GET /api/users/:user_id` - returns an individual user
* `POST /api/users/register` - registers a new user
* `POST /api/users/login` - logs in the user
* `PATCH /api/users/:user_id` - updates an individual user

### `spots`
* `GET /api/spots` - returns all spots 
* `GET /api/spots/:spot_id` - returns an individual spot

### `bookings`
* `GET /api/bookings` - gets all bookings
* `POST /api/bookings` - creates a new booking
* `DELETE /api/bookings/:booking_id` - deletes a booking