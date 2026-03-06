## API Endpoints

### `users`

- `GET /api/users` - return the current user information and associated trip data
  - *--> Used by various other pages for refreshing user data for currently logged in user (i.e. the current user)*
- `POST /api/users` - sign up a new user
  - *--> Used by `Signup Form` to signup a new user (can have side effect of logging in newly signed up user)*

### `auth`

- `GET /api/auth` - restore authorized session of logged in user
  - *--> Used by app to restore authroized session of logged in user if token expires or page is hard refreshed*
- `POST /api/auth` - log in
  - *--> Used by `Login Form` page*
- `DELETE /api/auth` - log out
  - *--> Used by `Logout Link` (a hidden form)*

### `trips`

- `GET /api/trips` - return a list of trips associated with the current user 
  - pass back `user_id` key in query params object  
  - *--> Used by `Dashboard` page*
- `GET /api/trips/<trip_id>` - return a specific trip and associated trip data
  - *--> Used by `Trip Overview` page*
- `POST /api/trips - create a new trip associated with the current user
  - pass back `user_id` in query params object
  - *--> Used by `Trip Create Form` (embedded in `Trip Overview` page)*
- `PATCH /api/trips/<trip_id>` - edit a specific trip
  - *--> Used by `Trip Edit Form` (embedded in `Trip Overview` page)*
- `DELETE /api/trips/<trip_id>` - delete a specific trip
  - *--> Used by `Trip Delete Button` on `Trip Overview` page*

### `memberships` (unnecessary)
- Routes for memberships are not needed at this time.
- Leverage members association with `trips` table
- If deemed necessary could use:
  - `GET /api/members/<trip_id>` - return a list of users who are members of a specific trip
  - *--> Used by `Trip Overview` page*

### `items`
- `GET /api/items` - return a list of items for a specific trip
  - pass back `trip_id` key in query params object 
  - *--> Used by `Pack List` page*
- `POST /api/items` - create a new item associated with a specific trip
  - pass back `trip_id` key in query params object 
  - *--> Used by `Create Item Form` (embedded on `Pack List` page)*
- `PATCH /api/items/<item_id>` - edit an item 
  - *--> Used by `Edit Item Form` (embedded on `Pack List` page)*
- `DELETE /api/items/<item_id>` - delete an item
  - *--> Used by `Delete Item Button` (embedded on `Pack List` page)*

### `events`
- `GET /api/events` - return a list of events for a specific trip
  - pass back `trip_id` key in query params object 
  - *--> Used by `Itinerary` page*
- `POST /api/events` - create a new event associated with a specific trip
  - pass back `trip_id` key in query params object
  - pass back `user_id` key in query params object 
  - *--> Used by `Event Create Form` (embedded on `Itinerary` page*
- `GET /api/events/<event_id>` - get a specific event's data
  - *--> Used by `Event` page*
- `PATCH /api/items/<event_id>` - edit an event 
  - *--> Used by `Event Edit Form` (embedded on `Itinerary` page and/or `Event` page)*
- `DELETE /api/items/<events_id>` - delete an event
  - *--> Used by `Event Delete Button` (embedded on `Itinerary` page and/or `Event` page)* 

### `attendees` (unnecessary)
- Routes for attendees are not needed at this time.
- Leverage attendees association with `events` table
- If deemed necessary could use:
  - `GET /api/attendees/<event_id>` - return a list of users who are attendees of a specific event
  - *--> Used by `Event` page and/or `Itinerary` page*

### `expenses` 
- `GET /api/expenses` - return a list of expenses for a specific trip
  - pass back `trip_id` key in query params object
  - *--> Used by `Cost Splitter` page*
- `POST /api/expenses` - create a new expense associated with a specific trip
  - pass back `trip_id` key in query params object
  - *--> Used by `Expense Create Form` (embedded in `Cost Splitter` page)*
- `PATCH /api/items/<expense_id>` - edit an expense 
  - *--> Used by `Expense Edit Form` (embedded in `Cost Splitter` page)*
- `DELETE /api/items/<expense_id>` - delete an expense
  - *--> Used by `Expense Delete Button` (embedded in `Cost Splitter` page)*

### `splits` (unnecessary)
- Routes for splits are not needed at this time.
- Leverage splits association with `events` table
- If deemed necessary could use:
  - `GET /api/splits/<expense_id>` - return a list of splits who are attendees of a specific event
  - *--> Used by `Cost Splitter` page*

