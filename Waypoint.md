[Back to Models](Models)

# Waypoint #

A Waypoint is a location where the [User](User) needs to complete a task. Waypoints are only relevant when linked to a [Challenge](Challenge). A Waypoint can be reused by multiple challenges.


```
#!javascript

{
  //The waypoint name
  name: { type: String, required: true },

  //The location of the waypoint. Only geo is required, the rest can be empty!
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

  //Decides if the location can be shown on the map or not. If true, using a hint for this waypoint by default makes the waypoint visible on the map. (if no hint text or image are defined) 
  locationHidden: { type: Boolean, default: true },

  //The type of waypoint. Options are Marker Waypoint (mkw), Mystery Person Waypoint (mpw) or User Generated Content (ugc). You can use this to decide which type of map marker to use.
  type: { type: String, options: "mkw, mpw, ugc" },

  //If Waypoint type is ugc, this will hold the type of content the waypoint expects
  ugcType: { type: String, options: 'text, video, picture' },

  //If Waypoint type is ugc, this will hold a description to show together with the UGC of the last player to complete the waypoint on the Waypoint completion screen
  ugcDescription: { type: String },

  //Limit the availability of the waypoint or not. If true, there should be conditions in days. start and/or end
  conditionsOn: { type: Boolean, default: false },
  
  //Object with condition properties, ignore when conditionsOn is false
  conditions: {
         //the name of the days, chained with comma's. Might be time conditions after each day with parentheses.(ex.: monday,friday(02:00-14:00),saturday)
         days : { type: String },
         start: { type: DateTime },
         end: { type: DateTime }
  },

  //The content to be shown when viewing the waypoint
  content: {
         text: { type: String },
         image: { 
                filename: String,
                mediaObjectId: String,
                fragmentId: String,
                ingestSpaceId: String,
                size: Number,
                filetype: String,
                metadata: XML,
                //This points to the file's location on MediaHaven. Use this in the app!
                url: String,
                //Probably empty
                videoPath: String
          },
          audio: {
                filename: String,
                mediaObjectId: String,
                fragmentId: String,
                ingestSpaceId: String,
                size: Number,
                filetype: String,
                metadata: XML,
                //This points to a keyframe image of the audio file
                url: String,
                //This is the location of the actual audio file
                videoPath: String
          },
          video: { 
                filename: String,
                mediaObjectId: String,
                fragmentId: String,
                ingestSpaceId: String,
                size: Number,
                filetype: String,
                metadata: XML,
                //This points to a keyframe image of the video file
                url: String,
                //This points to the actual location of the video file
                videoPath: String
          }
  },

  //A textual hint, usually a short description of what you should do to complete the waypoint. Use this instead of making the waypoint visible when it's not empty.
  hintText: { type: String },

  //A visual hint, usually picture of somewhere near the waypoint. Use this instead of making the waypoint visible when it's not empty.
  hintImage: {
          filename: String,
          mediaObjectId: String,
          fragmentId: String,
          ingestSpaceId: String,
          size: Number,
          filetype: String,
          metadata: XML,
          //This points to the file's location on MediaHaven. Use this in the app!
          url: String,
          //Probably empty
          videoPath: String
  },
  
  //If this is true, there should be a beaconUUID. It that case, it should be possible to complete the waypoint by being near an iBeacon with the correct UUID
  beaconEnabled: { type: Boolean, default: false },

  //Should be filled in if beaconEnabled is true
  beaconUUID: { type:String },

  ///QR token for generating QR codes. Might be left out when getting Challenges through the REST API for security reasons
  qr: { type: String, required: true }

  //Purely for information purposes. Check conditions if conditionsOn is true and returns true or false accordingly. If conditionsOn is false, this always returns true
  available: { type:Boolean }

  //True when the Waypoint is ready to be used in a Challenge, meaning all required fields are set. For the waypoints that get true to the Mobile app this should always be true.
  valid: { type: Boolean }

}

```
