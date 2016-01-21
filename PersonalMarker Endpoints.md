[Back to Endpoints](Endpoints)

# Get all personal markers #

**Description**: Gets a list of all [PersonalMarkers](PersonalMarker) that don't belong to the player

**Path**: /api/personalmarker/list

**Content type**: application/json

**Request type**: GET

**Response**:

{ personalmarkers: [[PersonalMarkers](PersonalMarker)] }

OR

{ personalmarkers: [] }

OR

[Error](Errors): 1051


# Get a personal marker by id#

**Description**: Gets a [PersonalMarker](PersonalMarker) by its id

**Path**: /api/personalmarker/<personalmarker_id>

**Content type**: application/json

**Request type**: GET

**Response**:

{ personalmarker: [PersonalMarker](PersonalMarker) Object,
  timesScanned: Number,
  lastScan : Datetime,
  score: Number }

OR

[Error](Errors): 1000, 1052
