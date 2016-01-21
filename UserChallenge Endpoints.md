[Back to Endpoints](Endpoints)

# Get UserChallenge #

**Description**: Given a [Challenge](Challenge) ID, it gets a [UserChallenge](UserChallenge) for the [User](User) if a non-completed one exists.

**Path**: /api/userchallenge/<challenge_id>

**Content type**: application/json

**Request type**: GET

**Response**:

[UserChallenge](UserChallenge) object

OR

[Error](Errors): 1000, 1010, 1025


# Start challenge for user/Create UserChallenge #

**Description**: Given a [Challenge](Challenge) ID, it creates a [UserChallenge](UserChallenge) for the [User](User) if none exists. If the optional extra parameter is set to true, the [User](User) is playing a more difficult version of the [Challenge](Challenge).

**Path**: /api/userchallenge/<challenge_id>/start/<extra(true|false)>

**Content type**: application/json

**Request type**: GET

**Response**:

[UserChallenge](UserChallenge) object

OR

[Error](Errors): 1000, 1010, 1021, 1022, 1034

# Stop challenge for user/Delete UserChallenge #

**Description**: Deletes a [UserChallenge](UserChallenge), thus stopping the [Challenge](Challenge), for a [User](User) based on a [Challenge ID](Challenge).

**Path**: /api/userchallenge/<challenge_id>/stop

**Content type**: application/json

**Request type**: GET

**Response**:

[UserChallenge](UserChallenge) object

OR

[Error](Errors): 1000, 1010, 1023


# Complete waypoint for UserChallenge for user #

**Description**: Puts a [Waypoint](Waypoint) in the completedWP list of a [UserChallenge](UserChallenge). If all Waypoints are completed, the [Challenge](Challenge) is completed and the score is added to the user. Also checks if the extra difficulty parameters have been met and adds bonus score to the total if they are. Lastly, if the [Waypoint](Waypoint) is a User Generated Content type, it checks for correct filetype and creates a [UserGeneratedContent](UserGeneratedContent) instance, uploads it and saves it in the database.

**Path**: /api/userchallenge/waypoint/complete

**Content type**: multipart/form-data

**Request type**: POST

**Request**: {"wpid":<waypoint_id>,"challengeid":<challenge_id>, "content_upload": file (in case of an UGC WP), "contentText": String (in case of UGC with text type)}

**Response**:

//If it was the last WP, it also updates the [User](User) object inside the [UserChallenge](UserChallenge) with the updated score

[UserChallenge](UserChallenge) Object

or 

[Error](Errors): 1000, 1010, 1025, 1027, 1031, 1032, 1033, 1042, 1043


# Complete waypoint for UserChallenge by scanning QR code #

**Description**: Puts a [Waypoint](Waypoint) in the completedWP list of a [UserChallenge](UserChallenge) if the player scans a QR Code. If all Waypoints are completed, the [Challenge](Challenge) is completed and the score is added to the user. Also checks if the extra difficulty parameters have been met and adds bonus score to the total if they are. Lastly, if the [Waypoint](Waypoint) is a User Generated Content type, it checks for correct filetype and creates a [UserGeneratedContent](UserGeneratedContent) instance, uploads it and saves it in the database.

**Path**: /api/userchallenge/waypoint/qr

**Content type**: multipart/form-data

**Request type**: POST

**Request**: {"qrcode":<qr_code>,"challengeid":<challenge_id>, "content_upload": file (in case of an UGC WP), "contentText": String (in case of UGC with text type)}

**Response**:

//If it was the last WP, it also updates the [User](User) object inside the [UserChallenge](UserChallenge) with the updated score

[UserChallenge](UserChallenge) Object

or 

[Error](Errors): 1000, 1010, 1025, 1027, 1031, 1032, 1033, 1042, 1043


# Complete waypoint for UserChallenge by being near Beacon #

**Description**: Puts a [Waypoint](Waypoint) in the completedWP list of a [UserChallenge](UserChallenge) if the player is near a beacon. If all Waypoints are completed, the [Challenge](Challenge) is completed and the score is added to the user. Also checks if the extra difficulty parameters have been met and adds bonus score to the total if they are. Lastly, if the [Waypoint](Waypoint) is a User Generated Content type, it checks for correct filetype and creates a [UserGeneratedContent](UserGeneratedContent) instance, uploads it and saves it in the database.

**Path**: /api/userchallenge/waypoint/beacon

**Content type**: multipart/form-data

**Request type**: POST

**Request**: {"beacon":<beaconUUID>,"challengeid":<challenge_id>, "content_upload": file (in case of an UGC WP), "contentText": String (in case of UGC with text type)}

**Response**:

//If it was the last WP, it also updates the [User](User) object inside the [UserChallenge](UserChallenge) with the updated score

[UserChallenge](UserChallenge) Object

or 

[Error](Errors): 1000, 1010, 1025, 1027, 1031, 1032, 1033, 1042, 1043


# Use a hint for a waypoint #

**Description**: Puts a [Waypoint](Waypoint) in the hintsUsed list of a [UserChallenge](UserChallenge). For using a hint, you have to pay a fixed amount of tokens. If you don't have enough tokens you can't see the hint.

**Path**: /api/userchallenge/<challenge_id>/waypoint/<waypoint_id>/hint

**Content type**: application/json

**Request type**: GET

**Response**:

[UserChallenge](UserChallenge) Object

or 

[Error](Errors): 1000, 1010, 1025, 1028, 1029, 1031, 1033