[Back to Models](Models)

# MeetingHotspotScan #

A MeetingHotspotScan is a link between a [MeetingHotspot](MeetingHotspot) and either two [Users](User) or one [User](User) with the bonus field set to true. It indicates a scan on a [MeetingHotspot](MeetingHotspot) has occurred and has to be unique. (players can't scan each other or the bonus QR multiple times)

```
#!javascript

{

  //The MeetingHotspot where the scan occurred
  meetingHotspot: { type: MeetingHotspot, required: true }

  //The Users who scanned each other or the bonus QR
  players: { type: User, required: true, many:true },

  //Indicating the bonus QR was scanned, in which case the players field will only hold one User
  bonus: { type: Boolean, required: true, default: false },

  //Score assigned for scan
  score: { type: Number, required: true }

}

```
