# Entrant

## Entrant
| Responsibilities                                                                                          | Collaborators |
| --------------------------------------------------------------------------------------------------------- | ------------- |
| Maintains lists of events the entrant is associated with, such as waitlisted, finalist, invited, and uninvited events. |               |
| Stores a list of event invites.                                                                           |               |
| Provides methods to retrieve event lists, such as `getWaitlistedEvents`, `getFinalistEvents`, `getInvitedEvents`, etc. |               |
| Allows adding events to specific lists (e.g., `addWaitlistedEvents`, `addFinalistEvents`).                |               |
| Manages event invites through private methods `addEventInvite` and `removeEventInvite`.                   |               |

## EntrantEventDetailsActivity
| Responsibilities                                                                                                                                          | Collaborators       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| Displays detailed information about an event for an entrant, such as event name, date, location, description, spots remaining, and waitlist capacity.    | `FirebaseFirestore` |
| Fetches event data from the database using the event ID (QR code value).                                                                                 | `DocumentSnapshot`  |
| Updates UI elements to show event details, including the number of available spots and geolocation usage.                                                |                     |
| Allows the entrant to leave an event via the `leaveButton`.                                                                                              |                     |
| Prompts the user with a confirmation dialog before leaving the event.                                                                                    |                     |
| Removes the entrant from the event's `waitlisted`, `finalists`, `invited`, and `cancelled` lists in the database.                                         |                     |
| Removes the entrant from the event's notification lists (`waitlistedNotifications` and `selectedNotifications`).                                         |                     |
| Updates the entrant's record in the database to remove the event from their associated lists (e.g., waitlisted, finalists, invited, uninvited).           | `Entrant`           |
| Navigates the user back to the `EventsHomeActivity` after leaving the event.                                                                             | `EventsHomeActivity`| 

## EntrantListsArrayAdapter
| Responsibilities                                                                                               | Collaborators |
| -------------------------------------------------------------------------------------------------------------- | ------------- |
| Extends `ArrayAdapter` to provide a custom adapter for displaying a list of entrant data in a `ListView`.     |               |
| Inflates a custom layout for each item in the list (`list_item`).                                              |               |
| Caches views for efficient rendering using the `ViewHolder` pattern.                                           |               |
| Populates each list item with data from the provided list of strings (entrant data).                           |               |
| Ensures smooth scrolling and efficient view recycling by reusing views (`convertView`).                        |               | 

# Event

## Event
| Responsibilities                                                                                                  | Collaborators |
| ----------------------------------------------------------------------------------------------------------------- | ------------- |
| Represents an event with attributes such as name, date, time, location, description, price, and capacity details. |               |
| Maintains lists of participants, including `waitlisted`, `finalists`, `cancelled`, and `selected`.                |               |
| Stores notifications for participants, such as waitlisted, selected, joined, and cancelled notifications.         |               |
| Provides getters and setters for all attributes, including event metadata like QR data, event ID, and geolocation. |               |
| Checks if an event is full based on the available capacity.                                                       |               |
| Overrides `equals` and `hashCode` for comparing events based on their unique event ID.                            |               |
| Allows adding entrants to the respective participant lists (e.g., `addWaitlisted`, `addFinalist`).                |               |
| Manages notifications by adding to and retrieving from notification lists.                                        |               | 

## EventList
| Responsibilities                                     | Collaborators |
| ---------------------------------------------------- | ------------- |
| Maintains a list of `Event` objects.                | `Event`       |
| Provides a getter method to retrieve the event list. |               |
| Allows adding new events to the list using `addEvent`. |               |

## EventArrayAdapter
| Responsibilities                                                                                                     | Collaborators                 |
| -------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| Extends `ArrayAdapter` to display event details such as name, date, time, address, and description in a custom layout. | `Event`                       |
| Inflates a custom layout (`content_event`) for each event item in the list.                                          |                               |
| Populates the layout with event-specific data, including name, date, time, and description.                         |                               |
| Provides an `onClickListener` for the event button to navigate to `EntrantEventDetailsActivity`.                     | `EntrantEventDetailsActivity` |
| Passes the event ID (`qrCodeValue`) and user ID to the `EntrantEventDetailsActivity` using an `Intent`.              |                               |

## CreateEvent
| Responsibilities                                                                                                                                               | Collaborators           |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| Manages the creation of events and adds them to the database.                                                                                                  | `FirebaseFirestore`     |
| Validates user inputs for event details (e.g., name, date, time, price, slots, waitlist capacity) before creation.                                             |                         |
| Generates a unique event ID and QR code for each event.                                                                                                       | `QRCodeWriter`          |
| Serializes the QR code to a string format and generates a hash for secure identification.                                                                     |                         |
| Updates the database to associate the created event with the organizer's profile.                                                                             | `FirebaseFirestore`     |
| Provides real-time validation for event attributes (e.g., date format, time format, price format, slot capacity).                                             |                         |
| Fetches organizer-specific data from the database to ensure the event is linked correctly.                                                                    |                         |
| Handles user interactions via buttons for creating or canceling an event.                                                                                     |                         |
| Retrieves and processes the organizer's facility details to include location information in the event.                                                        |                         |

## EventNotificationsArrayAdapter
| Responsibilities                                                                                                    | Collaborators                 |
| ------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| Extends `ArrayAdapter` to display event notifications in a custom `ListView`.                                      | `UserEventNotifications`      |
| Inflates a custom layout (`content_notifications_user`) for each notification item.                                |                               |
| Populates UI elements such as event name, date, time, and location with data from the `UserEventNotifications`.    |                               |
| Provides an `Accept` button to allow the user to accept an event invitation, moving it to their `finalistEvents`.  | `FirebaseFirestore`           |
| Provides a `Decline` button to allow the user to decline an event invitation, removing it from their `invitedEvents`. |                               |
| Updates the Firestore database to reflect the user's choice (accept or decline) for the event notification.         |                               | 

## EventQrScanner
| Responsibilities                                                                                                    | Collaborators                 |
| ------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| Manages the QR code scanning process for events.                                                                   | `IntentIntegrator`            |
| Requests camera permissions and starts the camera if permissions are granted.                                       | `ProcessCameraProvider`       |
| Displays a live camera preview using `PreviewView`.                                                                 |                               |
| Initiates the QR code scanner and handles the scan result, extracting the QR code data.                             | `FullscreenQrScanner`         |
| Navigates to `JoinEventDetailsActivity` with the scanned QR code value and user ID.                                 | `JoinEventDetailsActivity`    |
| Handles user interactions with the "back" and "ready" buttons.                                                      |                               | 

## EventsHomeActivity
| Responsibilities                                                                                                      | Collaborators               |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Manages the home screen of the application, including navigation between "My Events" and "Manage My Events" tabs.     | `TabLayout`                 |
| Integrates a toolbar with menu options for navigating to the user profile and notifications.                          | `ProfileActivity`, `UserNotifications` |
| Handles tab selection events to show or hide the appropriate Floating Action Buttons (`qrCodeScannerFAB`, `createEventFAB`). |                             |
| Provides a button for scanning QR codes to join events, navigating to `EventQrScanner`.                               | `EventQrScanner`            |
| Provides a button for creating events, navigating to the `CreateEvent` screen.                                        | `CreateEvent`               |
| Displays an alert dialog prompting users to sign up if they are not already registered, navigating to `SignUpActivity`. | `SignUpActivity`            |
| Handles menu item selections for accessing the user's profile or notifications.                                       |                             | 

## Callback\<T>
| Responsibilities                                                   | Collaborators |
| ------------------------------------------------------------------ | ------------- |
| Defines a generic interface for handling the completion of an asynchronous task. |               |
| Provides a method `onComplete` to handle the result of the asynchronous task. |               |

# Facility

## Facility
| Responsibilities                                                                                   | Collaborators |
| -------------------------------------------------------------------------------------------------- | ------------- |
| Represents a location where an event can be held.                                                 |               |
| Stores details about the facility, including name, address, city, province, country, and postal code. |               |
| Maintains identifiers for the facility (`facilityId`), organizer (`organizerId`), and device (`deviceId`). |               |
| Provides getter and setter methods for all attributes, allowing access and updates to facility information. |               |

## AddFacilityFragment
| Responsibilities                                                                                      | Collaborators               |
| ----------------------------------------------------------------------------------------------------- | --------------------------- |
| Manages the creation and editing of `Facility` objects.                                               | `Facility`                  |
| Initializes with default or provided facility data.                                                   |                             |
| Validates input fields (e.g., name, address, city, province, country, postal code).                   |                             |
| Interacts with the parent fragment or activity through `AddFacilityDialogListener` interface.         | `AddFacilityDialogListener` |
| Adds a new facility through the `addFacility` method.                                                 |                             |
| Updates an existing facility through the `updateFacility` method.                                     |                             |
| Maintains state for the current `Facility` object and determines whether the dialog is in edit mode. |                             |

