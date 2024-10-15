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
| Responsibilities                                       | Collaborators   |
| ------------------------------------------------------ | --------------- |
| Displays the details of the user such                  | UserController  |
| Allows the editing of the user's details               | EventController |
| Allows the user to opt in for notifications from Admin |                 |
| Displays all notifications the user has                |                 |
| Ability to turn on and off notifications               |                 |
| Ability to accept or decline invitations               |                 |
| Allows the upload of a profile picture                 |                 |
| Allows for the deletion of a profile picture           |                 |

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
| Ability to go to AdminProfilesActivity                       | AdminController           |
| Ability to exist admin mode and enter entrant/organizer mode |                           |

## AdminEventDetailsActivity
| Responsibilities                                                 | Collaborators       |
| ---------------------------------------------------------------- | ------------------- |
| View the details of an event                                     | EventController     |
| Remove hashed QR code data for an event                          | AdminEventsActivity |
| Delete the event being viewed                                    | OrganizerController |
| Go back to the previous page                                     | EntrantController   |
| Notify entrants and organizers of event or QR code data deletion | AdminController     |

## AdminImagesActivity
| Responsibilities                                     | Collaborators    |
| ---------------------------------------------------- | ---------------- |
| Displays all event images that exist in the database | AdminController  |
| Allows for selection and deletion of event images    | EventsController |

## AdminProfilesActivity
| Responsibilities                                       | Collaborators   |
| ------------------------------------------------------ | --------------- |
| Displays all user profiles that exist in the data base | UserController  |
| Allows for the selection and deletion of profiles      | AdminController |
| Allows the for the search and sort of profiles         |                 |
| Asks for the confirmation of profile deletions         |                 |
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
| Responsibilities                   | Collaborators    |
| ---------------------------------- | ---------------- |
| Stores the events in the database  | Event            |
| Updates the events in the database | EventDBConnector |
| Deletes the events in the database |                  |

## EventDBConnector
| Responsibilities                  | Collaborators |
| --------------------------------- | ------------- |
| Connects to the Firebase database | EventDB       |

## EventsHomeActivity
| Responsibilities                                                                 | Collaborators       |
| -------------------------------------------------------------------------------- | ------------------- |
| Displays the all events the user signed up for                                   | EventController     |
| Ability to leave the waitlist for any event upon user confirmation               | EntrantController   |
| Ability to navigate to EventsManageActivity                                      | OrganizerController |
| Allows the scanning of QR codes                                                  | UserController      |
| Displays the full details for an event upon interaction                          |                     |
| Ability to join the waitlist for an event upon user confirmation                 |                     |
| Adds entrant role to an user if they are joining the waitlist for the first time |                     |

## EventsManageActivity
| Responsibilities                                                  | Collaborators       |
| ----------------------------------------------------------------- | ------------------- |
| Displays all the events the organizer is the hosting              | EventController     |
| Ability to create new events                                      | OrganizerController |
| Ability to edit the details of events being hosted                | EntrantController   |
| Ability to limit the number of entrants for an event              |                     |
| Ability to send a notification to all cancelled entrants          |                     |
| Ability to generate a QR code for an event                        |                     |
| Ability to upload an event poster                                 |                     |
| Ability to sample a specified number of attendees                 |                     |
| Ability to send notifications to all entrants on the waiting list |                     |
| Ability to view all finalized entrants                            |                     |
| Ability to view all selected entrants                             |                     |
| Ability to view all waitlisted entrants                           |                     |
| Ability to view all cancelled entrants                            |                     |
| Ability to view the geo location of all entrants in the waitlist  |                     |
| Ability to enable or disable the geo location requirement         |                     |
