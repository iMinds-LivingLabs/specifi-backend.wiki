[Back to Models](Models)

# UserGeneratedContent #

A UserGeneratedContent is a link between a [User](User), [Challenge](Challenge), [Waypoint](Waypoint) and a piece of content. It is uploaded when playing a [UserChallenge](UserChallenge) by the player.


```
#!javascript

{
  //The User who created the content
  user: { type: User, required: true },

  //The Challenge where the content was created in
  challenge: { type: Challenge, required: true },
  
  //The Waypoint the content was created for
  waypoint: { type:Waypoint, required: true },

  //The UserChallenge instance the content was created for
  userchallenge: { type: UserChallenge, required: true },

  //The content uploaded by a User. Can be a picture, audio or video file
  content: {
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

  //In case the type of content is text
  contentText: { type:String }

}

```
