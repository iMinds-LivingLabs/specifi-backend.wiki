[Back to Endpoints](Endpoints)

# Get all active meeting hotspots #

**Description**: Gets a list of all [MeetingHotspots](MeetingHotspot) that are currently active

**Path**: /api/meetinghotspot/list

**Content type**: application/json

**Request type**: GET

**Response**:

{ meetinghotspots: [[MeetingHotspot](MeetingHotspot)] }

OR

{ meetinghotspots: [] }

OR

[Error](Errors): 1061


# Get a meeting hotspot by id#

**Description**: Gets a [MeetingHotspot](MeetingHotspot) by its id

**Path**: /api/meetinghotspot/<meetinghotspot_id>

**Content type**: application/json

**Request type**: GET

**Response**:

{ 
  meetinghotspot: [MeetingHotspot](MeetingHotspot) Object,
  playersScanned: Number //Players scanned so far,
  tokens: Number //Points earned by scanning players so far,
  bonusTokens: Number //Bonus points earned so far 
}

OR

[Error](Errors): 1000, 1062


# Get nearby meeting hotspots #

**Description**: Gets nearby [MeetingHotspots](MeetingHotspot) based on a location ("longitude,latitude" separated by a comma) and the maximum distance from that location in meters.

**Path**: /api/meetinghotspot/nearby/<location>/distance/<distance>

**Content** type: application/json

**Request** type: GET

**Response**:

{ meetinghotspot: [[MeetingHotspots](MeetingHotspot)] }

OR

{ meetinghotspot: [] }

OR

[Error](Errors): 1000, 1026


# Start participating in Meeting Hotspot #

**Description**: Adds the [User](User) to the [MeetingHotspot's](MeetingHotspot) players list if not already there. [User](User) has to be within a certain distance of the [MeetingHotspot's](MeetingHotspot) location to be able to join in.

**Path**: /api/meetinghotspot/<meetinghotspot_id>/start/<location(long,lat)>

**Content type**: application/json

**Request type**: GET


**Response**:

{success: true}

OR

[Error](Errors): 1000, 1062, 1063, 1064, 1065, 1066


# Stop participating in Meeting Hotspot #

**Description**: Removes the [User](User) to the [MeetingHotspot's](MeetingHotspot) players list if already there. Doesn't remove the [MeetingHotspotScans](MeetingHotspotScan) the [User](User) made.

**Path**: /api/meetinghotspot/<meetinghotspot_id>/stop

**Content type**: application/json

**Request type**: GET


**Response**:

{success: true}

OR

[Error](Errors): 1000, 1063, 1069


# Scan another User's QR code or the bonus QR code #

**Description**: Adds points to the scanning and scanned [User](User). Checks if both [Users](User) haven't scanned each other before at the [MeetingHotspot](MeetingHotspot) or if the [User](User) is scanning the bonus QR that was set in the [MeetingHotspotTemplate](MeetingHotspotTemplate). If successful, the endpoint creates a [MeetingHotspotScan](MeetingHotspotScan) which has saves the [MeetingHotspot](MeetingHotspot) and both [Users](User) or one [User](User) and the bonus field set to true to indicate a bonus scan.

**Path**: /api/meetinghotspot/scan

**Content type**: form-data

**Request type**: POST

**Request**: {
                 "id": The [MeetingHotspot](MeetingHotspot) ID,
                 "qr": QR code scanned (which is a [User](User) ID or the template id + '/' + qr),
                 "location": longitude,latitude
             }

**Response**:

{user: [User (with updated score)](User)}

OR

[Error](Errors): 1000, 1062, 1063, 1064, 1066, 1067, 1068, 1069, 1070, 1071, 1072, 1073, 1074, 1075, 1076, 1077