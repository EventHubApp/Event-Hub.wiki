# User

## User
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Keeps the user email     |         |
|Keeps the user phone number |  |
|Keeps the user's name||
|Keeps the user's unique username | |
|Keeps the user password||
|Keeps the user role||
|Keeps the profile picture||
|Keeps the list of events the user have signed up for||


## UserController
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Add/Delete users and update the database |User|
|Creates an user with the appropriate details| UserDB|
|Checks if the sign-in information matches with an user|SignInActivity|
|Updates appropriate user information|SignUpActivity|
|Adds/Deletes the events the user have signed up for||


## UserDB
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Stores Users in the Firestore database|UserDBConnector|
|Updates Users in the Firestore database|User|
|Deletes Users in the Firestore database|

## UserDBConnector
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Connects to the Firebase database|UserDB|

## SignInActivity
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Asks for the username  			  |User   								      |
|Asks for the user password 		|SignUpActivity   			  |
|Button to confirm sign in		 	| |
|Has an interactive element that can switch to SignUpActivity||

## SignUpActivity
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Asks for the username they would like   |        User |
|Asks for the user password they would like |SignInActivity  |
|Asks for what role they are signing up as (entrant/organizer)
|Button to confirm sign up | |
|Has an interactive element that can switch to SignInActivity||

# Events
