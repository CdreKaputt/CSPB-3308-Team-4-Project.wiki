## API Endpoints

### `auth`

- `GET /api/auth` - restore session on refresh (may not be necessary for this app with JWT tokens passed back and forth in cookies, double check this)
- `POST /api/auth/signup` - sign up
- `POST /api/auth/login` - log in
- `DELETE /api/session/logout` - log out