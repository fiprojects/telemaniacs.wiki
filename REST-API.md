### Service `/schedule`
(default date = today)
* `GET /[date/{date}]` - get schedule for all channels
* `GET /user/{userId}[/date/{date}]` - get schedule for user

### Service `/channel`
* `GET /` - get all channels
* `GET /type/{type}` - get by type
* `POST /add` - create
* `PUT /{id}` - update
* `DELETE /{id}` - remove
* `POST /{id}/follow` - follow
* `POST /{id}/unfollow` - unfollow

### Service `/transmission`
* `GET /{id}` - get by ID
* `GET /{id}/votings` - get votings
* `GET /{id}/rank` - get average rank
* `GET /name/{name}` - get by name
* `GET /type/{type}` - get by type
* `POST /add` - create
* `PUT /{id}` - update
* `DELETE /{id}` - remove
* `POST /occurrence/add` - create
* `PUT /occurrence/{occurrenceId}` - update occurrence
* `DELETE /occurrence/{occurrenceId}` - remove occurrence
* `POST /{id}/follow` - follow
* `POST /{id}/unfollow` - unfollow

### Service `/user-profile`
* `GET /{userId}/upcoming` - upcoming transmissions
* `PUT /{userId/vote-for/{transmissionId}` - add/update vote
* `GET /{userId}/channels` - user's favorite channels
* `GET /{userId}/transmissions` - user's favorite transmissions