# User

## User
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Stores the user email     |         |
|Stores the user phone number |  |
|Stores the user's name||
|Stores the user's unique username | |
|Stores the user password||
|Stores the user role||
|Stores the profile picture||
|Stores the list of events the user have signed up for||
|Stores the list of invites the user has|
|Stores the events the user are organizing||

## UserController
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Add/Delete users and update the database |User|
|Creates an user with the appropriate details| UserDB|
|Checks if the sign-in information matches with an user|SignInActivity|
|Updates appropriate user information|SignUpActivity|
|Adds/Deletes the events the user have signed up for||
|Adds/Updates/Deletes the invites the user has||
|Adds/Updates/Deletes the events the user organizes||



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

# Event

## Event
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Stores the list of users that signed up||
|Stores the list of users that have been invited||
|Stores the list of users that have accepted their invitation||
|Stores the list of organizers||
|Stores the location of the event||
|Stores the time of the event||

## EventController
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Add/Delete events and update the database|Event|
|Randomly selects attendees from the sign-up pool|EventDB|
|Notifies the user of an invite|UserController|
|Adds/Deletes Organizers from an event||
|Adds/Deletes an user from an event||
|Updates event information||

## EventDB
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Stores the events in the database|Event|
|Updates the events in the database|EventDBConnector|
|Deletes the events in the database||

## EventDBConnector
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Connects to the Firebase database|EventDB|

## EventListActivity
| Responsibilities                                             | Collaborators |
| ------------------------------------------------------------ | ------------- |
| Displays the list of events a given user can sign up for     | EventDB       |
| Allows the user to go to EventInformationActivity upon input |               |




