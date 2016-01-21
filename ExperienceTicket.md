[Back to Models](Models)

# ExperienceTicket #

An ExperienceTicket represents a bought (but not necessarily used) instance of an [Experience](Experience) by a [User](User) in exchange for tokens.

```
#!javascript

{

  //The experience that the ticket is for
  experience: { type: Experience, required: true },

  //The user who bought the ticket
  user: { type: User, required: true },

  //Whether the ticket is used up or not
  used: { type: Boolean, required: true },

  //Indicates the exact date and time the tickets was used
  usedDate: { type: Datetime }

}

```
