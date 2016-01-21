[Back to Models](Models)

# PersonalMarker #

A PersonalMarker is an easily scannable user generated QR code. It can be completed like a [Challenge](Challenge) and scanned (through a QR code) like a [Waypoint](Waypoint). A [User](User) can not complete his own PersonalMarker, nor can he see it on the map.

```
#!javascript

{

  //The name of the PersonalMarker
  name: { type: String, required: true }

  //The User who created the marker
  user: { type: User, required: true },

  //The place were the QR code will be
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
  }
}

```
