[Back to Models](Models)

# Scan #

A [Scan](Scan) is a combination of [scanner](User) and scanned ID which can be a [Waypoint](Waypoint) or [Personal Marker](PersonalMarker). It has a cooldown period before this specific instance can be created again. For each [Scan](Scan) there is a score and type provide.

```
#!javascript

{

  //The type of Model the scanned id is from. This can be a PersonalMarker or a Waypoint.
  type: { type: String, required: true }

  //The id of the QR code that was scanned.
  scanned: { type: String, required: true },

  //The User who created the Scan
  scanner: { type: User, required: true },
  
  //The score this scan is worth
  score: { type: Number, required: true }

}

```
