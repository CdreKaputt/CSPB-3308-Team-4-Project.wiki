## API Endpoints

### `auth`
Login - `login()`
- `GET /login` - render login form template
- `POST /login` - login an existing user

Signup = `signup()`
- `GET /signup` - render signup form template
- `POST /signup` - signup a new user

Logout - `logout()`
- `POST - /logout` - logout current user, remove from session

### `trips`
Return Trip Data - `trips()`
- `GET /trips` - return all trips associated with current user
- `GET /trips/<trip_id>` - return a single trip

Create a Trip - `new_trip()`
- `GET /trips/new` - render new trip form template
- `POST /trips/new` - create a new trip (add to database)

Edit a Trip - `edit_trip()`
- `GET /trips/edit/<trip_id>` - render trip edit form template
- `POST /trips/edit/<trip_id>` - update existing trip in database

Delete a Trip - `delete_trip()`
- `POST /trips/delete/<trip_id>` - remove a trip from the database

### `memberships` 

Return Membership Data
- No route needed, use `memberships` association on `Trip` model

Add a Member - `new_membership()`
- `POST /memberships/new` - Add a new member to a trip
  - pass back `trip_id` in hidden form input
  - pass back `user_id` in hidden form input

Remove a Member - `delete_membership()`
- `POST /memberships/delete/<membership_id>` - remove member from a trip (i.e. someone flaked)

### `items`

Return Item Data - `items()`
- No route needed, use `items` association on `Trip` model

Add Item to Pack List - `new_item()`
- `GET /items/new` - render new item form template
- `POST /items/new` - create a new item associated with a specific trip
  - pass back `trip_id` key in hidden form input

Edit an Item - `edit_item()`
- `GET /items/edit` - render item edit form template
- `POST /items/eidt/<item_id>` - edit an item

Remove an Item - `delete_item()`
- `POST /items/delete/<item_id>` - delete an item from a trip

### `events`

Return All Event Data - `trip_events()`
- `GET /events/<trip_id>` - show all events for a trip

Return Event Data - `event_overview()`
- `GET /<event_id>` - render event show template for specific event

Add new event - `new_event()`
- `GET /<trip_id>/new` - render new event form template
- `POST /<trip_id>/new` - create a new event associated with a specific trip
  - pass back `trip_id` key in hidden form input
  - pass back `user_id` key in hidden form input

Edit an event - `edit_event()`
- `GET edit/<event_id>` - render event edit form 
- `POST edit/<event_id>` - edit an event

Delete an event - `delete_event()`
- `POST /events/<events_id>` - delete an event

### `attendees`
Return attendees Data
- No route needed, use `attendees` association on `Event` model

Add new attendee - `new_attendee()`
- No form, logged in user who is a member of a trip clicks a button (form) to join event
- `POST /attendees/new` - Add a new attendee to an event
  - pass back `event_id` key in hidden form input
  - pass back `user_id` key in hidden form input

Remove an attendee - `delete_attendee()`
- `POST /attendees/delete/<attendee_id>` - remove attendee from an event

### `expenses` 
No route needed, use `expenses` association on `Trip` model

Add an expense - `new_expense()`
- `GET /expenses/new` - render new expense form template
- `POST /api/expenses` - create a new expense associated with a specific trip
  - pass back `trip_id` key in hidden form input

Edit an expense - `edit_expense()`
- `GET /expenses/edit/<expense_id>` - render expense edit form template
- `POST /expenses/edit/<expense_id>` - edit an expense 

Delete an expense - `delete_expense()`
- `DELETE /expenses/delete/<expense_id>` - delete an expense

### `splits` 
- REACH GOAL (not ready to impliment)
- Represents shared (split) portion of expenses for members of a trip

### Discovery

Return Public Trip Data - `discovery()`
- `GET /discovery` - render discovery page template
  - Makes a query to trips table to select all "public" trips
  - Returns list of trips with (trip_name, trip_id, membership count, trip_start_date, trip_end_date
  - Rendered discovery template should display list of trips as links to `GET /trips/<trip_id>