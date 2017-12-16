### Service `/schedule`
* `GET /date/{date}` - get schedule for all channels for specified date [DONE]
* `GET /user/{userId}/date/{date}` - get schedule for user [DONE]

### Service `/channel`
* `GET /` - get all channels [DONE]
* `GET /{id}` - get channel [DONE]
* `GET /type/{type}` - get by type [DONE]
* `POST /add` - create [DONE]
* `PUT /{id}` - update [DONE]
* `DELETE /{id}` - remove [DONE]
* `POST /{userId}/follow/{channelId}` - follow [DONE]
* `POST /{userId}/unfollow/{channelId}` - unfollow [DONE]

### Service `/transmission`
* `GET /{id}` - get by ID [DONE]
* `GET /{id}/votings` - get votings (1)
* `GET /{id}/rank` - get average rank (1)
* `GET /name/{name}` - get by name (4)
* `GET /type/{type}` - get by type (4)
* `POST /add` - create [DONE]
* `PUT /{id}` - update [DONE]
* `DELETE /{id}` - remove (2)
* `POST /occurrence/add` - create occurrence (3)
* `PUT /occurrence/{occurrenceId}` - update occurrence (3)
* `DELETE /occurrence/{occurrenceId}` - remove occurrence (3)
* `POST /{id}/follow` - follow (1)
* `POST /{id}/unfollow` - unfollow (1)

### Service `/user-profile`
* `GET /{userId}/upcoming-{timespan}` - upcoming transmissions [DONE]
* `PUT /{userId/vote-for/{transmissionId}` - add/update vote [DONE]
* `GET /{userId}/channels` - user's favorite channels [DONE]
* `GET /{userId}/transmissions` - user's favorite transmissions [DONE]