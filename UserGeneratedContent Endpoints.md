[Back to Endpoints](Endpoints)

# Get Last UserGenerated content for Challenge/Waypoint #

**Description**: Gets the last uploaded and processed [UserGeneratedContent](UserGeneratedContent) for a [Waypoint](Waypoint) in a specific [Challenge](Challenge). It will return null if no [UserGeneratedContent](UserGeneratedContent) is found or none is ready to be downloaded yet.

**Path**: /api/ugc/challenge/<challenge_id>/waypoint/<waypoint_id>

**Content type**: application/json

**Request type**: GET

**Response**:

{ ugc: [UserGeneratedContent](UserGeneratedContent) Object }

OR

{ ugc: null }

OR

[Error](Errors): 1000


# Rate UserGeneratedContent #

**Description**: Rates the content of a [UserGeneratedContent](UserGeneratedContent) [Waypoint](Waypoint).

**Path**: /api/ugc/rate

**Content type**: form-data

**Request type**: POST

**Request**: { id: [UserGeneratedContent](UserGeneratedContent) id, score: Number }

**Response**:

{ success: true}


OR

[Error](Errors): 1000, 1041, 1044, 1045, 1046