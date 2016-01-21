[Back to Endpoints](Endpoints)

# Get the all-time highscores#

**Description**: Gets all time highscore, consisting of tokens earned per player. You can pass a top argument that limits the list to the amount given. Default top 100.

**Path**: /api/highscore/<top>

**Content type**: application/json

**Request type**: GET

**Response**:

[{ _id: [User](User) Object,
   totalScore: Number} ]

OR

[]

OR

[Error](Errors): 1101

# Get the weekly highscores#

**Description**: Gets highscores for the current week, consisting of tokens earned per player this week. You can pass a top argument that limits the list to the amount given. Default top 100.

**Path**: /api/highscore/weekly/<top>

**Content type**: application/json

**Request type**: GET

**Response**:

[{ _id: [User](User) Object,
   totalScore: Number} ]

OR

[]

OR

[Error](Errors): 1102


# Get player relative highscores#

**Description**: Gets player relative highscore, consisting the 10 nearest players. If there are enough players ahead and behind the player in the rankings, the list will show the 5 nearest players ahead and the 5 nearest behind the current player. This endpoint requires the [User](User) to be logged in.

**Path**: /api/highscore/personal

**Content type**: application/json

**Request type**: GET

**Response**:

[{ _id: [User](User) Object,
   totalScore: Number} ]

OR

[]

OR

[Error](Errors): 1103