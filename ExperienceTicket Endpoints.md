[Back to Endpoints](Endpoints)

# Gets all your tickets#

**Description**: Gets a list of all [Experiences](Experience) you have tickets for plus the amount.

**Path**: /api/experienceticket/list

**Content type**: application/json

**Request type**: GET

**Response**:

{ tickets:[{experience: [Experience](Experience), myTickets: Number, usedTickets: Number}] }

OR

{ tickets: [] }

OR

[Error](Errors): 1088


# Get an ExperienceTicket by id#

**Description**: Gets an [ExperienceTicket](ExperienceTicket) by its id

**Path**: /api/experienceticket/<experienceticket_id>

**Content type**: application/json

**Request type**: GET

**Response**:

{ 
  ticket: [ExperienceTicket](ExperienceTicket) Object
}

OR

[Error](Errors): 1000, 1088


# Use ticket #

**Description**: Use [tickets](ExperienceTicket) for an [Experience](Experience). Marks the [ExperienceTickets](ExperienceTicket) as used and fills in the usage date. 

**Path**: /api/experienceticket/use

**Content type**: form-data

**Request type**: POST

**Request**: {
                 "id": The [Experience](Experience) ID,
                 "amount": Number (minimum 1)
             }

**Response**:

{ experience: [Experience](Experience), usedTickets: Number (number of tickets used), myTickets: Number (remaining tickets for the [Experience](Experience)) }

OR

[Error](Errors): 1000, 1088, 1089, 1091, 1092