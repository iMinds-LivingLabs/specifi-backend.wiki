[Back to Endpoints](Endpoints)

# Check if server is up #

**Description**: Returns "connection: 1" if the server is up and running. Also returns the version of the backend.

**Path**: /api/ping

**Request type**: GET

**Response** : {"connection": "1",
          "version": "x.x.x" }


# Gets all game settings #

**Description**: Returns a list of all [GameSettings](GameSetting)'

**Path**: /api/settings

**Request type**: GET

**Response** : 

{"settings": [[GameSettings](GameSetting)]}

OR

[Errors](Errors): 1040


# Get nearby active challenges, meeting hotspots and personal markers #

**Description**: Gets nearby active [Challenges](Challenge), [Meeting Hotspots](Meeting Hotspot) and [Personal Markers](Personal Marker) based on a location ("longitude,latitude" separated by a comma) and the maximum distance from that location in meters.

**Path**: /api/nearby/<location>/distance/<distance>

**Content** type: application/json

**Request** type: GET

**Response**:

{ challenges: [Challenge](Challenge) array,
  meetinghotspots: [Meeting Hotspot](MeetingHotspot) array, 
  personalmarkers: [Personal Marker](PersonalMarker) array }

OR

[Error](Errors): 1000, 1010, 1026