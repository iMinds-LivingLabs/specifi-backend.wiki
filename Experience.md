[Back to Models](Models)

# Experience #

An Experience is an event that [Users](User) can buy in exchange for tokens they have earned.

```
#!javascript

{
   //The title of the experience
   name: { type: String, required: true},

   //Who's offering this experience
   offeredBy: { type: String },

   //A short explanation of the experience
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

   //The first day of the event
   start: { type: Types.Date},
  
   //The last day of the experience
   end: { type: Types.Date },

   //Accompanying picture for the experience
   picture: {
            filename: String,
            mediaObjectId: String,
            fragmentId: String,
            ingestSpaceId: String,
            size: Number,
            filetype: String,
            metadata: XML,
            //This points to the file's location on MediaHaven. Use this in the app!
            url: String,
            videoPath: String
    },

    //Total number of tickets available for the experience
    tickets: { type: Number, required: true },

    //The cost in tokens per ticket
    cost: { type: Number, required: true },
        
    //Whether or not to show the experience in the experience store
    inStore: { type: Boolean, required: true }

}

```
