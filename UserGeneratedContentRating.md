[Back to Models](Models)

# UserGeneratedContentRating #

A UserGeneratedContentRating is a rating given by a [User](User) to another [User's](User) content uploaded to a [UserGeneratedContent](UserGeneratedContent) [Waypoint](Waypoint). A [User](User) can't rate his own content.

```
#!javascript

{
  //Content being rated
  content: { type: UserGeneratedContent, required: true},

  //The creator of the content
  contentCreator: { type: User, required: true},

  //The User giving the score
  rater: { type: User, required: true },

  //Score given by rater
  score: { type:Number, required: true }

}

```
