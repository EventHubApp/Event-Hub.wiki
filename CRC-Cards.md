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
| Responsibilities                                       | Collaborators      |
| ------------------------------------------------------ | ------------------ |
| Add/Delete users and update the database               | User               |
| Creates an user with the appropriate details           | UserDB             |
| Checks if the sign-in information matches with an user | UserSignInActivity |
| Updates appropriate user information                   | UserSignUpActivity |
| Adds/Deletes the events the user have signed up for    |                    |
| Adds/Updates/Deletes the invites the user has          |                    |
| Adds/Updates/Deletes the events the user organizes     |                    |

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

## UserSignInActivity
| Responsibilities                                             | Collaborators      |
| ------------------------------------------------------------ | ------------------ |
| Asks for the username                                        | User               |
| Asks for the user password                                   | UserSignUpActivity |
| Button to confirm sign in                                    |                    |
| Has an interactive element that can switch to SignUpActivity |                    |

## UserSignUpActivity
| Responsibilities                           | Collaborators      |
| ------------------------------------------ | ------------------ |
| Asks for the username they would like      | User               |
| Asks for the user password they would like | UserSignInActivity |
## UserProfileActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |

## UserNotificationsActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
# Event

## Event
| Responsibilities                                             | Collaborators |
| ------------------------------------------------------------ | ------------- |
| Stores the list of users that signed up                      |               |
| Stores the list of users that have been invited              |               |
| Stores the list of users that have accepted their invitation |               |
| Stores the list of organizers                                |               |
| Stores the location of the event                             |               |
| Stores the time of the event                                 |               |
| Stores the event poster image                                |               |
| Stores the QR code for the event                             |               |

## EventController
| Responsibilities                                 | Collaborators  |
| ------------------------------------------------ | -------------- |
| Add/Delete events and update the database        | Event          |
| Randomly selects attendees from the sign-up pool | EventDB        |
| Notifies the user of an invite                   | UserController |
| Adds/Deletes Organizers from an event            |                |
| Adds/Deletes an user from an event               |                |
| Updates event information                        |                |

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

## EventsUpcomingActivity

| Responsibilities                                             | Collaborators    |
| ------------------------------------------------------------ | ---------------- |
| Displays the list of events a given user can sign up for     | EventDB          |
| Allows the user to go to EventInformationActivity upon input | EventsController |
|                                                              |                  |
|                                                              |                  |

## EventQRScanner
| Responsibilities                                                      | Collaborators             |
| --------------------------------------------------------------------- | ------------------------- |
| Allows the user to scan an QR code to view information about an event | EventsUpcomingActivity    |
| Ability to go back to the EventsUpcomingActivity                      | UserProfileActivity       |
| Ability to go to the EventList                                        | UserNotificationsActivity |
| Ability to go to the UserProfileActivity                              | EventsController          |
| Ability to go to the UserNotificationsActivity                        | EventListActivity         |

## EventInformationActivity
| Responsibilities                                      | Collaborators             |
| ----------------------------------------------------- | ------------------------- |
| Shows a page with the complete details of an event    | EventUpcomingActivity     |
| Able to go back to the EventsUpcomingActivity         | EventsController          |
| Able to sign up for the event viewed                  | UserProfileActivity       |
| Ability to go to the MyEventsActivity                 | UserNotificationsActivity |
| Ability to go to the UserProfileActivity              | EventListActivity         |
| Ability to go to the UserNotificationsActivity        |                           |
| Shows the EventSignUpFragment to confirm registration |                           |

## EventListActivity
| Responsibilities                                                 | Collaborators             |
| ---------------------------------------------------------------- | ------------------------- |
| Displays a list of events the user has signed up for             | UserController            |
| Ability to leave the waitlist                                    | EventController           |
| Ability to go to the UserNotificationsActivity                   | UserProfileActivity       |
| Ability to go to the UserProfileActivity                         | UserNotificationsActivity |
| Ability to go to EventUpcomingActivity                           | EventUpcomingActivity     |
| Ability to go to EventManageActivity if the user is an organizer | EventManageActivity       |

## EventManageActivity
| Responsibilities                                                   | Collaborators            |
| ------------------------------------------------------------------ | ------------------------ |
| Displays a list of events the user has createad                    | UserController           |
| Ability to go to EventCreateActivity                               | EventController          |
| Ability to go to UserNotificationsActivity                         | UserNotificationActivity |
| Ability to go to UserProfileActivity                               | UserProfileActivity      |
| Ability to go to EventUpcomingActivity                             | EventUpcomingActivity    |
| Ability to go to EventListActivity                                 | EventListActivity        |
| Ability to go to EventInformationActivity for an event they manage | EventInformationActivity |

## EventCreateActivity
| Responsibilities                          | Collaborators            |
| ----------------------------------------- | ------------------------ |
| Creates an event with input from the user | UserController           |
| Ability to go back to the previous page   | EventController          |
| Ability to go to UserNotificationActivity | UserNotificationActivity |
| Ability to go to UserProfileActivity      | UserProfileActivity      |
| Ability to go to EventUpcomingActivity    | EventUpcomingActivity    |

## EventSignUpFragment
| Responsibilities                               | Collaborators   |
| ---------------------------------------------- | --------------- |
| Confirmation of user event sign up             | EventController |
| Displays the details of the event confirmed    |                 |
| Able to cancel and return to the previous page |                 |

