[Back to Endpoints](Endpoints)

# Get all active challenges #

**Description**: Gets all [Challenges](Challenge) with status Active.

**Path**: /api/challenge/list

**Content type**: application/json

**Request type**: GET

**Response**:

{ challenges: [Challenge](Challenge) array }

OR

[Error](Errors): 1000, 1010

# Get an active challenge #

**Description**: Gets a specific [Challenge](Challenge).

**Path**: /api/challenge/<challenge_id>

**Content** type: application/json

**Request** type: GET

**Response**:

[Challenge](Challenge) Object

OR

[Error](Errors): 1000, 1010, 1021


# Get nearby active challenges #

**Description**: Gets nearby active [Challenges](Challenge) based on a location ("longitude,latitude" separated by a comma) and the maximum distance from that location in meters.

**Path**: /api/challenge/nearby/<location>/distance/<distance>

**Content** type: application/json

**Request** type: GET

**Response**:

{ challenges: [Challenge](Challenge) array }

OR

[Error](Errors): 1000, 1010, 1026

