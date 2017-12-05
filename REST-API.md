### Service `/schedule`
(default date = today)
* `GET /[date/{date}]` - get schedule for all channels
* `GET /user/{userId}[/date/{date}]` - get schedule for user

### Service `/channel`
* `GET /` - get all channels (1)
* `GET /{id}` - get channel (2)
* `GET /type/{type}` - get by type (1)
* `POST /add` - create (2)
* `PUT /{id}` - update (2)
* `DELETE /{id}` - remove (1)
* `POST /{id}/follow` - follow (1)
* `POST /{id}/unfollow` - unfollow (1)

### Service `/transmission`
* `GET /{id}` - get by ID (1)
* `GET /{id}/votings` - get votings (1)
* `GET /{id}/rank` - get average rank (1)
* `GET /name/{name}` - get by name (4)
* `GET /type/{type}` - get by type (4)
* `POST /add` - create (2)
* `PUT /{id}` - update (2)
* `DELETE /{id}` - remove (2)
* `POST /occurrence/add` - create occurrence (3)
* `PUT /occurrence/{occurrenceId}` - update occurrence (3)
* `DELETE /occurrence/{occurrenceId}` - remove occurrence (3)
* `POST /{id}/follow` - follow (1)
* `POST /{id}/unfollow` - unfollow (1)

### Service `/user-profile`
* `GET /{userId}/upcoming` - upcoming transmissions
* `PUT /{userId/vote-for/{transmissionId}` - add/update vote
* `GET /{userId}/channels` - user's favorite channels
* `GET /{userId}/transmissions` - user's favorite transmissions