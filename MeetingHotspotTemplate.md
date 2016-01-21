[Back to Models](Models)

# MeetingHotspotTemplate #

A MeetingHotspotTemplate is a template for running [MeetingHotspots](MeetingHotspot). It describes the name, duration, location, status and whether or not there are bonus points available at the [MeetingHotspot](MeetingHotspot). It also describes whether the [MeetingHotspot](MeetingHotspot) is a recurring or one time event.

```
#!javascript

{

  //The name of the MeetingHotspot
  name: { type: String, required: true }

  //An accompanying message for the MeetingHotspot
  message: { type: String, required: false }

  //The location of the MeetingHotspot
  location: { 
        geo: [longitude, latitude],
        country: String (ex.: "Belgium"),
        postcode: String (ex.: "9000"),
        state: String (ex.: "Flanders"),
        suburb: String (ex.: "Gent"),
        street2: String (ex.: "Gaston Crommenlaan 8, 9000 Gent, Belgium"),
        street1: String (ex.: "Gaston Crommenlaan"),
        name: String (ex.: "Zuiderpoort Building 3"),
        number: String (ex.: "8")
  },

  //The duration of each instance of the MeetingHotspot (in minutes)
  duration: { type: Number, required: true, default: 10 },
  
  //The status of the template, 0 for disabled, 1 for active. Only active MeetingHotspotTemplates can become MeetingHotspots.
  status: { type: String, options: '0, 1' },

  //Whether the template will spawn a MeetingHotspot at a specific datetime (see start)
  fixed: { type: Boolean, required: false },

  //The datetime the template should spawn a MeetingHotspot if it is fixed
  start: { type: Datetime, required: false },

  //Whether the MeetingHotspot will have bonus points available. This will be in the form of scanning a QR code which holds the id of the MeetingHotspot template
  bonus: { type: Boolean, required: false },

  //The number of bonus points a player gets when he scans the bonus QR
  bonusPoints: { type: Number, required: false },

  //Whether the MeetingHotspot will have a Super Bonus QR
  superBonus: { type: Boolean, required: false },

  //The number of points a player gets when scanning the Super Bonus QR
  superBonusPoints: { type: Number, required: false }
}

```
