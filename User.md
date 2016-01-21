[Back to Models](Models)

# User #

A User is a player in the game but can also be a [Challenge](Challenge) creator if given admin rights.

```
#!javascript

{
  //Username must be between 5 and 12 characters long and unique
  username: { type: String, required: true, unique: true },

  name: { 
        first:{ type: String },
        last:{ type: String }, 
  },

  //Should be a valid email address
  email: { type: string, required: true, unique: true },

  //Password will not be returned in API calls
  password: { type: String, required: true },

  //Total score/tokens gathered by user
  score: { type: Number, default: 0 },

  //Whether or not the user can access the CMS
  isAdmin: { type: Boolean, default: false },

  birthyear: { type: String },

  gender: { type: String, options: ['Male', 'Female']},

  //Photo will be a link to the file on the MediaHaven site
  photo: { 
        filename: String,
        mediaObjectId: String,
        fragmentId: String,
        ingestSpaceId: String,
        size: Number,
        filetype: String,
        metadata: XML,
        //This points to the file's location on MediaHaven. Use this in the app!
        url: String,
        //Probably empty, ignore for User
        videoPath: String
   },

   isAdmin: { type: Boolean, default: false }
}

```
