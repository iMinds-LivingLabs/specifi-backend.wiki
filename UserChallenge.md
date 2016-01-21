[Back to Models](Models)

# UserChallenge #

A UserChallenge is an instance of a [Challenge](Challenge) being played or completed by a [User](User).
It tracks the progress of the player by saving the completed [Waypoints](Waypoint) where hints have been used.

```
#!javascript

{
  //The Challenge being played
  challenge: { type: Challenge, required: true },

  //The player
  user: { type: User, required: true },

  //The Waypoints the player has completed
  completedWP: [ type: Waypoint ],

  //The Waypoints where the player used a hint, eventually through use of dark magic we will use this to calculate the final score a player gets from completing the challenge
  hintsUsed: [ type: Waypoint ],

  //True if the Challenge is completed by the User. Is set automatically if all Waypoints are completed.
  complete: { type:Boolean, default: false },

  //Start datetime of the Challenge
  start: { type:Datetime },

  //End datetime of the Challenge
  end: { type: Datetime },

  //If the User selects an extra difficulty when starting the Challenge, this should be true
  extradifficulty: { type: Boolean }

  //Holds the total tokens earned when completing the Challenge
  score: { type: Number }
}

```
