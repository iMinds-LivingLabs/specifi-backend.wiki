[Back to Models](Models)

# ActionLog #

An ActionLog is trace of all actions that add (or subtract) points for [Users](User).

```
#!javascript

{

  //The user receiving the point change
  user: { type: User, required: true },

  //The id of the action
  action: { type: String, required: true },

  //The Model of the action
  actionType: { type: String, required: true },

  //The score change
  score: { type: Number, required: true }

}

```
