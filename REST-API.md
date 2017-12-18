### Demo
GET http://localhost:8080/pa165/rest/channel - List of all channels
GET http://localhost:8080/pa165/rest/channel/1 - Channel details
GET http://localhost:8080/pa165/rest/schedule/date/0 - Schedule of all channels for today
PUT http://localhost:8080/pa165/rest/user/1/vote-for/1 with body `{ "rating": 0, "comment": "Hello world" }` - Adds comment to transmission with ID 1 as user with ID 1

### Service `/schedule`
In the following API, date is supplied as offset, that means `date = 0` is today, `date = -1` is yesterday, `date = 1` is tommorrow.

* `GET /schedule/date/{date}` - get schedule for all channels for specified date
* `GET /schedule/user/{userId}/date/{date}` - get schedule for user
* `GET /schedule/currentDate` - current date & time used in application

### Service `/channel`
* `GET /channel` - get all channels
* `GET /channel/{id}` - get channel by ID
* `GET /channel/type/{type}` - get channel by type
* `POST /channel/add` - create
* `PUT /channel/{id}` - update
* `DELETE /channel/{id}` - remove
* `POST /channel/{userId}/follow/{channelId}` - follow channel
* `POST /channel/{userId}/unfollow/{channelId}` - unfollow channel

### Service `/transmission`
* `GET /transmission/{id}` - get by ID
* `GET /transmission/{id}/votings` - get votings for specified transmission
* `GET /transmission/name/{name}` - get by name
* `GET /transmission/type/{type}` - get by type
* `POST /transmission/add` - create
* `PUT /transmission/{id}` - updat
* `DELETE/transmission /{id}` - remove
* `POST /transmission/occurrence/add` - create occurrence
* `PUT /transmission/occurrence/{occurrenceId}` - update occurrence
* `DELETE /transmission/occurrence/{occurrenceId}` - remove occurrence
* `POST /transmission/{id}/follow/{userId}` - follow transmission by specified user
* `POST /transmission/{id}/unfollow/{userId}` - unfollow transmission by specified user

### Service `/user-profile`
* `GET /user-profile/{userId}/upcoming-{timespan}` - upcoming transmissions in specified timespan
* `PUT /user-profile/{userId}/vote-for/{transmissionId}` - add/update vote for specified transmission
* `GET /user-profile/{userId}/channels` - user's favorite channels
* `GET /user-profile/{userId}/transmissions` - user's favorite transmissions