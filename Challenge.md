[Back to Models](Models)

# Challenge #

A Challenge is a a template for all available Challenges in the game. When you start a Challenge as a [User](User), a [UserChallenge](UserChallenge) instance is created to track progress.

```
#!javascript

{
  name: { type:string, required: true },

  description: { type: String },

  //Only geo is required! The rest might be empty.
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

  //Use the url property for getting the file from MediaHaven servers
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
        //Probably empty, ignore for Challenge
        videoPath: String
  },
  
  //Max tokens you can earn by completing the challenge
  tokens: { type: Number, required: true, default: 1 },

  //The waypoints for the Challenge
  waypoints: [ type: Waypoint ],

  //The status of the Challenge, either 0 (disabled) or 1 (active), disabled challenges should not be shown
  status: { type: Number, required: true, default: 0},

  //Expected duration of the challenge in minutes
  expectedDuration: { type: Number, required: true, default: 30 },

  //Determines if you can play the Challenge again after already completing it once
  repeatable: { type: Boolean, required: true, default: true },

  //User who created the Challenge
  createdBy: { type: User, required: false },
  
  //Organisation offering the Challenge
  createdByOrganisation: { type: String, required: false },

  //Credits
  credits: { type: String, required: false },

  //If the user should get the option to play a more difficult version of the challenge, this should be true
  extradifficulty: { type: Boolean, default: false},

  //This should be filled in if extradifficulty is true. It's a time limit in minutes.
  timelimit: { type: Number },

  //This should be filled in if extradifficulty is true. It's the extra tokens a player can earn if he completes the difficult requirements as well. If he completes the challenge without achieving the extra difficulty requirements, he just gets the normal tokens for the challenge.
  extratokens: { type: Number },

  //QR token for generating QR codes for the Challenge. Might be left out when getting Challenges through the REST API for security reasons
  qr: { type:String, required: true }

}

```