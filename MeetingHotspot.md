[Back to Models](Models)

# MeetingHotspot #

A MeetingHotspot is a link between a [MeetingHotspotTemplate](MeetingHotspotTemplate) and [Players](User). It has a start and end datetime. A MeetingHotspot is basically a live instance of a [MeetingHotspotTemplate](MeetingHotspotTemplate).

```
#!javascript

{

  //The template the MeetingHotspot is running
  template: { type: MeetingHotspotTemplate, required: true }

  //The Users who are participating in the MeetingHotspot
  players: { type: User, required: true, many:true },

  //The start date and time of the MeetingHotspot. Before this time, no scans can be done.
  start: { type: Datetime, required: true },
  
  //The end date and time of the MeetingHotspot. After this time, no scans can be done. This is start + template.duration
  end: { type: Datetime, required: true }

}

```
