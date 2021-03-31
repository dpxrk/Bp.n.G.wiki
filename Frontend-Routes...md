### `/` 
* Splash page
* Shows description of the website

### `/login`
* Route showing a form for user login.

### `/signup`
* Route showing a form for new users sign up.

### `/explore`
* Route showing a map for new users to look for new bookings

### `/` (When user is authenticated)
* Route will display a search bar asking for "location, check in date, checkout, and guests"
* Route will have a shopping cart form added on the side to check out specific states

### `/<:state>`
* Route for the logged in user to search for bookings in the state

### `/<:state>/<int:booking_id>`
* Route that will show the user a specific booking in the given state

### `/checkout`
* Route that will show finalized trip of multiple bookings

### `/<int:userId>/message`
* Route that will allow the user to message the host

### `/reservations`
* Routes will be able to see previous, current, and future reservations; place to edit reservations




