# User

## User
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Keeps the user email     |         |
|Keeps the user phone number |  |
|Keeps the unique user name | |
|Keeps the user password
|Keeps the permission level of the user
|Keeps the profile picture

## SignInActivity
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Asks for the username  			  |User   								      |
|Asks for the user password 		|SignUpActivity   			  |
|Button to confirm sign in		 	| |
|Has an interactive element that can switch to SignUpActivity

## SignUpActivity
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Asks for the username they would like   |        User |
|Asks for the user password they would like |SignInActivity  |
|Asks for what role they are signing up as (entrant/organizer)
|Button to confirm sign up | |
|Has an interactive element that can switch to SignInActivity

## UserDB
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Stores Users in the Firestore database|UserDBConnector|
|Updates Users in the Firestore database|User|
|Deletes Users in the Firestore database|

## UserDBConnector
|Responsibilities                 |Collaborators                     |
|-------------------------------|-----------------------------|
|Connects to the Firebase database|UserDB


