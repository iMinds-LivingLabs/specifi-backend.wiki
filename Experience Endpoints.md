[Back to Endpoints](Endpoints)

# Get all experiences #

**Description**: Gets a list of all [Experiences](Experience) plus some booking data

**Path**: /api/experience/list

**Content type**: application/json

**Request type**: GET

**Response**:

{ experiences: [{experience:[Experience](Experience), ticketsSold: Number, myTickets: Number, usedTickets: Number}] }

OR

{ experiences: [] }

OR

[Error](Errors): 1082


# Get an Experience by id#

**Description**: Gets a [Experience](Experience) by its id

**Path**: /api/experience/<experience_id>

**Content type**: application/json

**Request type**: GET

**Response**:

{ 
  experience: [Experience](Experience) Object,
  ticketsSold: Number,
  myTickets: Number, 
  usedTickets: Number
}

OR

[Error](Errors): 1000, 1081


# Buy tickets for an Experience #

**Description**: Buy one or more [tickets](ExperienceTicket) for an [Experience](Experience). Deducts the necessary tokens from the [User's](User) score.

**Path**: /api/experience/buy

**Content type**: form-data

**Request type**: POST

**Request**: {
                 "id": The [Experience](Experience) ID,
                 "amount": number of tickets the player wants
             }

**Response**:

{tickets: [[ExperienceTicket](ExperienceTicket) objects], user: updated [User](User) object}

OR

[Error](Errors): 1000, 1081, 1083, 1084, 1085 , 1086 , 1087 