## API Endpoints

### `users`

- `GET /api/users` - return the current user information and associated trip data
- `POST /api/users` - sign up a new user
* Used by signup form to signup a new user (can have side effect of logging in newly signed up user)
* Used by various other pages for refreshing user data for currently logged in user (i.e. the current user)

### `auth`

- `GET /api/auth` - restore authorized session of logged in user
- `POST /api/auth` - log in
- `DELETE /api/auth` - log out
* Used by app to restore authroized session of logged in user if token expires or page is hard refreshed
* Used by `Login Form` page and `Logout Link` (hidden form) to process user authorization

### `trips`

- `GET /api/trips` - return a list of trips associated with the current user 
  - pass back `user_id` key in query params object  
  - *--> Used by `Trip Overview` page*
- `POST /api/trips - create a new trip associated with the current user
  - pass back `user_id` in query params object
- `GET /api/trips/<trip_id>` - return a specific trip and associated trip data
- `PATCH /api/trips/<trip_id>` - edit a specific trip
- `DELETE /api/trips/<trip_id>` - delete a specific trip
* Used by `Dashboard` page
* Used by `Trip Overview` page
* Used by `Trip Edit Form` and `Delete

### `memberships` (unnecessary)
- Routes for memberships are not needed at this time.
- Leverage members association with `trips` table
- If deemed necessary could use:
  - `GET /api/members/<trip_id>` - return a list of users who are members of a specific trip

### `items`
- `GET /api/items` - return a list of items for a specific trip
  - pass back `trip_id` key in query params object 
- `POST /api/items` - create a new item associated with a specific trip
  - pass back `trip_id` key in query params object 
- `PATCH /api/items/<item_id>` - edit an item 
- `DELETE /api/items/<item_id>` - delete an item

### `events`
- `GET /api/events` - return a list of events for a specific trip
  - pass back `trip_id` key in query params object 
- `POST /api/events` - create a new event associated with a specific trip
  - pass back `trip_id` key in query params object
  - pass back `user_id` key in query params object 
- `GET /api/events/<event_id>` - get a specific event's data
- `PATCH /api/items/<event_id>` - edit an event 
- `DELETE /api/items/<events_id>` - delete an event
* Used by `Itinerary` page
* Used by `Event Forms` pages (fors can be nested on Itinerary page) 

### `attendees` (unnecessary)
- Routes for attendees are not needed at this time.
- Leverage attendees association with `events` table
- If deemed necessary could use:
  - `GET /api/attendees/<event_id>` - return a list of users who are attendees of a specific event
* Used by `Event` page and/or by `Itinerary` page

### `expenses` 
- `GET /api/expenses` - return a list of expenses for a specific trip
  - pass back `trip_id` key in query params object 
- `POST /api/expenses` - create a new expense associated with a specific trip
  - pass back `trip_id` key in query params object
- `PATCH /api/items/<expense_id>` - edit an expense 
- `DELETE /api/items/<expense_id>` - delete an expense
* Used by `Cost Splitter` page

### `splits` (unnecessary)
- Routes for splits are not needed at this time.
- Leverage splits association with `events` table
- If deemed necessary could use:
  - `GET /api/splits/<expense_id>` - return a list of splits who are attendees of a specific event
* Used by `Cost Splitter` page

