# `Backend Routes`

## HTML
* `GET /` `StaticPagesController#root`

## `API Endpoints`
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature.
* `POST /api/users` - sign up .
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `subscriptions` (Do I have to route to any subscriptions?)
* `POST /api/subscriptions` - create a new subscription
* `DELETE /api/session` - delete a subscription(leaving a channel or DM)
### `messages`
* `POST /api/messages` - create new message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - delete a message
### `channels`
* `GET /api/channels/:id` - return the channel
* `POST /api/channels` - create a channel
* `PATCH /api/channels/:id` - edit a channel
* `DELETE /api/channels/:id` - delete a channel
### `direct_messages`
* `GET /api/direct_messages/:id` - return the direct_messages
* `POST /api/direct_messages` - create a direct_messages
* `PATCH /api/direct_messages/:id` - edit a direct_messages
* `DELETE /api/direct_messages/:id` - delete a direct_messages