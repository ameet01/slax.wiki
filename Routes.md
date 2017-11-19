## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### users
* `GET /api/users` - User Search and Displaying Users in Channel
* `GET /api/users/:id` - Show user information
* `POST /api/users` - Sign Up
* `PATCH /api/users/:userid` - Change user information

### session
* `POST /api/session` - Sign In
* `DELETE /api/session` - Sign Out

### channels
* `GET /api/channels` - Display Channel List
* `GET /api/channels/:id` - Show channel information
* `POST /api/channels` - Create New Channel
* `DELETE /api/channels/:id` - Delete Channel
* `PATCH /api/channels/:id` - Update Channel

### messages
* `POST /api/messages` - Create New Message
* `PATCH /api/messages/:id` - Edit New Message
* `DELETE /api/messages` - Delete Message

## Frontend Routes
* `/` - homepage
* `/login` - Sign In Page
* `/signup` - Sign Up Page
* `/channels/:channel_id` - Channel Display Page
* `/channels/:channel_id/info` - Channel Display Page with Channel Info Sidebar

