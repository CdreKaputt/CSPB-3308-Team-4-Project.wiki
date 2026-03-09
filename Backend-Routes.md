## API Endpoints

### `users`

- `GET /api/users` - return the current user data
  - *--> Used by various pages for refreshing user data for currently logged in user (i.e. the current user)*
  - NICE to HAVE: add friends to a trip by search of user by user name
    - pass back `username` key in query params object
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
- `POST /api/trips` - create a new trip associated with the current user
  - pass back `user_id` in query params object
  - *--> Used by `Trip Create Form` (embedded in `Trip Overview` page)*
- `PATCH /api/trips/<trip_id>` - edit a specific trip
  - *--> Used by `Trip Edit Form` (embedded in `Trip Overview` page)*
- `DELETE /api/trips/<trip_id>` - delete a specific trip
  - *--> Used by `Trip Delete Button` on `Trip Overview` page*

### `members` 

- `GET /api/members/` - return a list of users who are members of a specific trip
  - pass back `trip_id` in query params object
  - NOTE: `trip.members` association can be used instead to reduce unnecessary api call)
  - *--> Used by `Trip Overview` page*
- `POST /api/members` - Add a new member to a trip
  - pass back `trip_id` key in query params object
  - pass back `user_id` key in query params object (user to add not current user)
  - *--> Used by `Add Member Form` (embedded on `Trip Overview` page)*
- `DELETE /api/members/<member_id?` - remove member from a trip (i.e. someone flaked)
  - *--> Used by `Remove Member Button` on `Trip Overview` page*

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
  - *--> Used by `Event Create Form` (embedded on `Itinerary` page)*
- `GET /api/events/<event_id>` - get a specific event's data
  - *--> Used by `Event` page*
  - NOTE: THIS PAGE DOES NOT EXIST IN OUR DESIGN CURRENTLY
- `PATCH /api/events/<event_id>` - edit an event 
  - *--> Used by `Event Edit Form` (embedded on `Itinerary` page and/or `Event` page)*
- `DELETE /api/events/<events_id>` - delete an event
  - *--> Used by `Event Delete Button` (embedded on `Itinerary` page and/or `Event` page)* 

### `attendees`
- `GET /api/attendees` - return a list of users who are attendees of a specific event
  - pass back `event_id` in query params object
  - NOTE: `event.attendees` association can be used instead to reduce unnecessary api call
  - *--> Used by `Itinerary` page and/or `Event` page*
- `POST /api/attendees` - Add a new attendee to an event
  - pass back `event_id` key in query params object
  - pass back `user_id` key in query params object (current user id as current user elects to attend events)
  - *--> Used by `Add Attendee Form` (embedded on `Itinerary` page and/or `Event` page)*
- `DELETE /api/attendees/<attendee_id>` - remove attendee from a event
  - *--> Used by `Remove Attendee Button` on `Itinerary` page and/or `Event` page*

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
  - *--> Used by `Expense Delete Button` on `Cost Splitter` page*

### `splits` (This is going to be a tricky one, suggest adding it as a REACH goal and introducing an `Event` page as higher priority)
- `GET /api/splits/` - return a list of splits for a specific expense
  - pass back `expense_id` in query params object
  - NOTE: `expense.splits` association can be used instead to reduce unnecessary api call
  - *--> Used by `Cost Splitter` page*
- `POST /api/splits/` - add a split(s) for an expense
  - pass back `expense_id` in query params object
  - pass back list of `user_ids` in query params object
  - *--> Used by `Expenses POST/PATCH` routes*
    - NOTE: calculation and input of splits to be a side effect of adding or editing an expense