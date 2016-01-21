[Back to Endpoints](Endpoints)

# Register a new user #

**Description**: Registers a new [player](User) in the game. By default, a player can accept [Challenges](Challenge) and earn tokens, but for now he can not yet create [Challenges](Challenge).

**Path**: /api/user/register

**Request**: {"username": "John121", "email":"john.doe@gmail.com", "password":"12345", "password_confirm":"12345", "gender":"Male", "birthyear":"1985", "photo_upload":file}

**Content type**: multipart/form-data

**Request type**: POST

**Response**:

{ success: true }

OR

[Error](Errors): 1001, 1002, 1003, 1007, 1008, 1009, 1011, 1012, 1013

# Login #

**Description**: Logs in a [User](User). Email and password are required.

**Path**: /api/user/login

**Content type**: application/json

**Request type**: POST

**Request**: {"email":"john.doe@gmail.com","password":"12345"}

**Response**:

[User](User) object

OR

[Error](Errors): 1000, 1004, 1005

# Logout #

**Description**: Logs out a [User](User).

**Path**: /api/user/logout

**Content type**: application/json

**Request type**: POST

**Response**: 

{ success: true }

OR

[Error](Errors): 1000, 1010

# Change password #

**Description**: Changes the password for a [User](User). Requires the old password, and the newPassword twice.

**Path**: /api/user/changepassword

**Request**: {"oldPassword":string,"newPassword":string,"newPassword_confirm":string}

**Content type**: application/json

**Request type**: POST

**Response**: 

{ success: true }

OR

[Error](Errors): 1000, 1006, 1010, 1012

# Get user info #

**Description**: Returns a [User](User) object.

**Path**: /api/user/<user_id>

**Content type**: application/json

**Request type**: GET

**Response**: 

[User](User) Object

OR

[Error](Errors): 1000, 1004, 1010

# Get all UserChallenges for User#

**Description**: Get all [the UserChallenges](UserChallenge) for a [User](User), or his completed [Challenges](Challenge).

**Path**: /api/user/<user_id>/challenges/<complete(true|false)>

**Content type**: application/json

**Request type**: GET

**Response**:

Array of [UserChallenge](UserChallenge) Objects

OR

[Error](Errors): 1000, 1010

# Check if Username exists #

**Description**: Checks if a [User](User) already has the same username. This endpoint is just for real-time validation as you type, registering checks again for username uniqueness.

**Path**: /api/user/<username>/username/unique

**Content type**: application/json

**Request type**: GET

**Response**:

{unique:true}

OR

[Error](Errors): 1001, 1007

# Check if Email exists #

**Description**: Checks if a [User](User) already exists for that email. This endpoint is just for real-time validation as you type, registering checks again for email uniqueness.

**Path**: /api/user/<email>/email/unique

**Content type**: application/json

**Request type**: GET

**Response**:

{unique:true}

OR

[Error](Errors): 1001, 1002


# Edit user info #

**Description**: All [User](User) fields can be edited here (besides password, username, score and email).

**Path**: /api/user/edit

**Content type**: application/json

**Request type**: POST

**Response**:

[User](User) object

OR

[Error](Errors): 1014, 1015, 1016


# Forgot password #

**Description**: Sets a reset password key and sends a reset password email to the [User's](User) email address

**Path**: /api/user/<email>/forgotpassword

**Content type**: application/json

**Request type**: GET

**Response**:

{ success: true }

OR

[Error](Errors): 1000, 1017


# Reset password #

**Description**: Takes an email together with a reset password key and new password and changes the [User's](User) password while signing him in.

**Path**: /api/user/resetpassword

**Request**: {"email":string,"resetPasswordKey":string,"newPassword":string,"newPassword_confirm":string}

**Content type**: application/json

**Request type**: POST

**Response**:

[User](User) object

OR

[Error](Errors): 1000, 1005, 1012, 1018, 1020