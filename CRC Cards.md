# User

## User
| Responsibilities                                    | Collaborators |
| --------------------------------------------------- | ------------- |
| Stores the user's unique userID that we generate    |               |
| Stores the user's unique device                     |               |
| Stores the user's name                              |               |
| Stores the user's email                             |               |
| Stores the user's phone number (Which may be empty) |               |
| Stores the profile picture                          |               |

## UserController
| Responsibilities                                       | Collaborators      |
| ------------------------------------------------------ | ------------------ |
| Add/Delete users and update the database               | User               |
| Creates an user with the appropriate details           | UserDB             |
| Checks if the sign-in information matches with an user | UserSignUpActivity |
| Updates appropriate user information                   |                    |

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

## UserSignUpActivity
| Responsibilities                           | Collaborators |
| ------------------------------------------ | ------------- |
| Gets the name of the user                  | User          |
| Gets the email of the user                 | UserDB        |
| Gets the optional phone number of the user |               |
| Gets the unique device ID of the user      |               |

## UserProfileActivity
| Responsibilities                                       | Collaborators |
| ------------------------------------------------------ | ------------- |
| Displays the details of the user such                  |               |
| Allows the editing of the user's details               |               |
| Allows the user to opt in for notifications from Admin |               |

## UserNotificationsActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
# Entrant
## Entrant
| Responsibilities                                                   | Collaborators |
| ------------------------------------------------------------------ | ------------- |
| Stores the list of events the entrant have joined the waitlist for | User          |
| Stores the list of events the entrant have signed up for           |               |
| Contains the user data of the entrant                              |               |
## EntrantController
| Responsibilities                                                    | Collaborators |
| ------------------------------------------------------------------- | ------------- |
| Adds/Deletes the entrants and update the database                   | Entrant       |
| Updates the list of events the entrant have joined the waitlist for | EntrantDB     |
| Updates the list of events the entrant have signed up for           |               |
| Gets entrants from the database                                     |               |
## EntrantDB
| Responsibilities                            | Collaborators      |
| ------------------------------------------- | ------------------ |
| Stores the entrant in the Firebase database | Entrant            |
| Updates entrants in the database            | EntrantDBConnector |
| Deletes entrants in the database            |                    |
## EntrantDBConnector
| Responsibilities                  | Collaborators |
| --------------------------------- | ------------- |
| Connects to the Firebase database | EntrantDB     |
# Organizer
## Organizer
| Responsibilities                                | Collaborators     |
| ----------------------------------------------- | ----------------- |
| Stores the organizer's facility                 | User              |
| Stores the events that the organizer is hosting | OrganizerFacility |
| Contains the user data of the organizer         |                   |
## OrganizerFacility
| Responsibilities                   | Collaborators |
| ---------------------------------- | ------------- |
| Stores the data of the facility    | Organizer     |
| Stores who the facility belongs to |               |
## OrganizerController
| Responsibilities                                 | Collaborators     |
| ------------------------------------------------ | ----------------- |
| Adds/Deletes organizers and updates the database | Oragnizer         |
| Adds/Deletes an facility to an organizer         | OrganizerFacility |
| Adds events to the orgranizer event list         | OrganizerDB       |
| Deletes events from the organizer event list     | EventController   |
| Modifies events from the organizer event list    |                   |
| Gets organizers from the database                |                   |
## OrganizerDB
| Responsibilities                           | Collaborators        |
| ------------------------------------------ | -------------------- |
| Stores organizers in the Firebase database | OrganizerDBConnector |
| Updates organizers in the database         | Organizer            |
| Deletes organizers in the database         |                      |
## OrganizerDBConnector
| Responsibilities                  | Collaborators |
| --------------------------------- | ------------- |
| Connects to the Firebase database | OrganizerDB   |
# Admin
## Admin
| Responsibilities                    | Collaborators |
| ----------------------------------- | ------------- |
| Contains the user data of the admin | User          |
## AdminController
| Responsibilities                   | Collaborators |
| ---------------------------------- | ------------- |
| Updates admin data in the database | Admin         |
|                                    | AdminDB       |
## AdminDB
| Responsibilities               | Collaborators |
| ------------------------------ | ------------- |
| Updates admins in the database | Admin         |
## AdminDBConnector
| Responsibilities                  | Collaborators |     |
| --------------------------------- | ------------- | --- |
| Connects to the Firebase database | AdminDB       |     |
## AdminFacilityActivity
| Responsibilities                                                                                | Collaborators       |
| ----------------------------------------------------------------------------------------------- | ------------------- |
| Display a list of all facilities                                                                | OrganizerController |
| Ability to select facilities that the admin would like to delete                                | EntrantController   |
| Confirm deletion of selected facilities                                                         | EventController     |
| Notify entrants and organizers of deletion with another dialog box showing successful deletions | AdminEventActivity  |
| Ability to go to AdminEventsActivity                                                            |                     |
| Ability to go to AdminImagesActivity                                                            |                     |
| Ability to go to AdminProfilesActivity                                                          |                     |
| Ability to exist admin mode and enter entrant/organizer mode                                    |                     |
## AdminEventsActivity
| Responsibilities                                             | Collaborators             |
| ------------------------------------------------------------ | ------------------------- |
| Displays a list of all events                                | OrganizerController       |
| Ability to search through events                             | EntrantController         |
| Ability to sort the list of events                           | EventController           |
| Able to go to AdminEventDetailsActivity for any event        | AdminEventDetailsActivity |
| Ability to go to AdminFacilitiesActivity                     | AdminImagesActivity       |
| Ability to go to AdminImagesActivity                         | AdminProfilesActivity     |
| Ability to go to AdminProfilesActivity                       |                           |
| Ability to exist admin mode and enter entrant/organizer mode |                           |
## AdminEventDetailsActivity
| Responsibilities             | Collaborators |
| ---------------------------- | ------------- |
| View the details of an event |               |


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

