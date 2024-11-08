Here are the updated CRC cards with all attributes and functions associated with the class, excluding Android-related ones:

---

# Entrant

## Entrant
| Responsibilities                                                                                          | Collaborators |
| --------------------------------------------------------------------------------------------------------- | ------------- |
| Maintains lists of events the entrant is associated with, such as waitlisted, finalist, invited, and uninvited events. |               |
| Stores a list of event invites.                                                                           |               |
| Provides methods to retrieve event lists: `getWaitlistedEvents`, `getFinalistEvents`, `getInvitedEvents`, `getUninvitedEvents`. |               |
| Allows adding events to specific lists: `addWaitlistedEvents`, `addFinalistEvents`, `addInvitedEvents`, `addUninvitedEvents`. |               |
| Manages event invites through private methods: `addEventInvite` and `removeEventInvite`.                   |               |

**Attributes**:
- `ArrayList<String> waitlistedEvents`
- `ArrayList<String> finalistEvents`
- `ArrayList<String> invitedEvents`
- `ArrayList<String> uninvitedEvents`
- `ArrayList<String> invites`

---

## EntrantEventDetailsActivity
| Responsibilities                                                                                                                                          | Collaborators       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| Displays detailed information about an event for an entrant: name, date, location, description, spots remaining, and waitlist capacity.                   | `FirebaseFirestore` |
| Fetches event data from the database using the event ID (QR code value).                                                                                 | `DocumentSnapshot`  |
| Updates the entrant's record in the database: removes the event from associated lists (`waitlisted`, `finalists`, `invited`, `uninvited`).                | `Entrant`           |
| Allows the entrant to leave an event via `entrantLeaveEvent`.                                                                                            |                     |
| Removes the entrant from event-related lists in the database: `waitlisted`, `finalists`, `invited`, `cancelled`.                                         |                     |
| Removes the entrant from event notification lists: `waitlistedNotifications`, `selectedNotifications`.                                                   |                     |

**Attributes**:
- `DocumentSnapshot document`
- `String location`
- `String date`
- `String eventName`
- `String time`
- `Boolean usesGeolocation`
- `String description`
- `String qrCodeValue`
- `String deviceId`

**Methods**:
- `entrantLeaveEvent()`

---

## EntrantListsArrayAdapter
| Responsibilities                                                                                               | Collaborators |
| -------------------------------------------------------------------------------------------------------------- | ------------- |
| Extends `ArrayAdapter` to display a list of entrant data in a `ListView`.                                      |               |
| Populates each list item with data from the provided list of strings.                                          |               |
| Implements efficient view recycling using the `ViewHolder` pattern.                                           |               |

**Attributes**:
- `ArrayList<String> entrants`

---

# Event

## Event
| Responsibilities                                                                                                  | Collaborators |
| ----------------------------------------------------------------------------------------------------------------- | ------------- |
| Represents an event with attributes such as name, date, time, location, description, price, and capacity details. |               |
| Manages participant lists: `waitlisted`, `finalists`, `cancelled`, `selected`.                                    |               |
| Manages notifications: `waitlistedNotifications`, `selectedNotifications`, `joinedNotifications`, `cancelledNotifications`. |               |
| Provides getter and setter methods for attributes: `getName`, `getDate`, `getQRData`, `getLocation`, etc.          |               |
| Adds participants to specific lists: `addWaitlisted`, `addFinalist`, `addSelected`, `addCancelled`.                |               |

**Attributes**:
- `String name`
- `String date`
- `String time`
- `String location`
- `String description`
- `String price`
- `int eventSlots`
- `int waitListCapacity`
- `String qrCodeData`
- `String qrHash`
- `String eventID`
- `Boolean geoLocation`
- `Boolean waitlistNotifications`
- `Boolean selectedNotifications`
- `Boolean cancelledNotifications`
- `ArrayList<String> waitlisted`
- `ArrayList<String> finalists`
- `ArrayList<String> selected`
- `ArrayList<String> cancelled`
- `ArrayList<String> waitlistedNotificationsList`
- `ArrayList<String> selectedNotificationsList`
- `ArrayList<String> joinedNotificationsList`
- `ArrayList<String> cancelledNotificationsList`

---

## EventList
| Responsibilities                                     | Collaborators |
| ---------------------------------------------------- | ------------- |
| Maintains a list of `Event` objects.                | `Event`       |
| Adds events to the list using `addEvent`.           |               |
| Retrieves the list of events with `getEventList`.   |               |

**Attributes**:
- `ArrayList<Event> eventList`

---

## EventArrayAdapter
| Responsibilities                                                                                                     | Collaborators                 |
| -------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| Extends `ArrayAdapter` to display event details such as name, date, time, address, and description in a custom layout. | `Event`                       |
| Populates the layout with event-specific data.                                                                      |                               |
| Provides an `onClickListener` for navigation to `EntrantEventDetailsActivity`.                                       | `EntrantEventDetailsActivity` |

---

## JoinEventDetailsActivity
| Responsibilities                                                                                                      | Collaborators               |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Displays event details (e.g., name, date, location, description, spots remaining) based on the scanned QR code value. | `FirebaseFirestore`, `Event` |
| Manages user interactions for joining the event (e.g., adding to waitlist or receiving notifications).                | `Entrant`, `Event`          |
| Prompts users to sign up if they are not registered.                                                                  | `SignUpActivity`            |
| Adds users to the event waitlist and notification lists based on their preferences.                                   |                             |
| Creates a new entrant in the database if they do not already exist.                                                   |                             |
| Navigates back to the `EventsHomeActivity` after successfully registering for an event.                               | `EventsHomeActivity`        |

**Attributes**:
- `ActivityJoinEventDetailsBinding binding`
- `DocumentSnapshot document`
- `String location`
- `String date`
- `String eventName`
- `String time`
- `Boolean usesGeolocation`
- `String description`
- `FirebaseFirestore db`
- `String qrCodeValue`
- `String deviceId`

**Methods**:
- `onCreate(Bundle savedInstanceState)`: Initializes the activity and fetches event details.
- `showRegistrationDialog()`: Displays a dialog for registering for the event.
- `createNewEntrant(String userId)`: Creates a new entrant in the Firestore database.
- `navigateToEventsHome()`: Navigates to the Events Home screen.
- `addEntrantToWaitlist()`: Adds the entrant to the event's waitlist.
- `addEventToEntrant()`: Links the event to the entrant in the database.
- `addEntrantToNotis(AtomicBoolean chosenForLottery, AtomicBoolean notChosenForLottery)`: Adds the entrant to event notification lists based on their preferences.

---

## FullscreenQrScanner
| Responsibilities                                                                                             | Collaborators                 |
| ------------------------------------------------------------------------------------------------------------ | ----------------------------- |
| Extends `CaptureActivity` from the ZXing library to implement a fullscreen QR code scanner.                 | `com.journeyapps.barcodescanner.CaptureActivity` |
| Initializes a custom layout for the QR code scanner.                                                        | `DecoratedBarcodeView`        |
| Handles user interactions with the back arrow button to close the scanner.                                  |                               |

**Attributes**:
- None

**Methods**:
- `initializeContent()`: Sets up the custom layout (`activity_fullscreen_qr_scanner`) for the scanner and returns the `DecoratedBarcodeView`.
- `onCreate(Bundle savedInstanceState)`: Initializes the activity and sets up the back arrow click listener to close the scanner.

---
# Facility

## Facility
| Responsibilities                                                                                   | Collaborators |
| -------------------------------------------------------------------------------------------------- | ------------- |
| Represents a location where an event can be held.                                                 |               |
| Stores details such as name, address, city, province, country, postal code, organizer ID, and device ID. |               |
| Provides getter and setter methods for all attributes.                                            |               |

**Attributes**:
- `String facilityName`
- `String streetAddress1`
- `String streetAddress2`
- `String city`
- `String province`
- `String country`
- `String postalCode`
- `String organizerId`
- `String deviceId`

---

# Activity

## MainActivity
| Responsibilities                                                                                         | Collaborators         |
| -------------------------------------------------------------------------------------------------------- | --------------------- |
| Displays a splash screen as the first activity when the app is launched.                                | `EventsHomeActivity`  |
| Initializes user information in shared preferences if it does not already exist (e.g., `isSignedUp`).   | `SharedPreferences`   |
| Delays navigation to the home screen (`EventsHomeActivity`) for 2 seconds using a handler.               |                       |
| Ensures `MainActivity` is closed after navigating to prevent users from returning to it.                 |                       |

**Attributes**:
- None

**Methods**:
- `onCreate(Bundle savedInstanceState)`: Initializes the splash screen, checks shared preferences, and sets up a delay to navigate to the next activity.

---

# Fragment

## ManageMyEventsFragment
| **Responsibilities**                                                                                                                                                 | **Collaborators**                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| Displays and manages the events created by the organizer.                                                                                                           | `Event`, `Facility`               |
| Listens for real-time updates to the organizer's events and facilities in Firestore.                                                                                | `FirebaseFirestore`               |
| Updates the event list dynamically as changes occur in the database.                                                                                                | `OrganizerEventArrayAdapter`      |
| Allows the organizer to create a new facility or edit an existing one using `AddFacilityFragment`.                                                                  | `AddFacilityFragment`             |
| Associates facilities with organizers and updates Firestore collections (`events`, `facilities`, `organizers`) accordingly.                                         | `CollectionReference`             |
| Checks if the organizer is signed up before allowing them to create a facility.                                                                                     | `SignUpActivity`                  |

### **Attributes**
- `FragmentManageMyEventsBinding binding`: Handles binding for fragment layout.
- `TextView facilityCreated`: Displays the name of the created facility.
- `Button createFacilitiesButton`: Allows the creation of new facilities.
- `Facility existingFacility`: Represents the currently selected facility.
- `FirebaseFirestore db`: Instance to interact with Firestore.
- `CollectionReference eventsRef`: Firestore collection for events.
- `CollectionReference facilitiesRef`: Firestore collection for facilities.
- `CollectionReference organizersRef`: Firestore collection for organizers.
- `ArrayList<Event> eventList`: Stores the list of events for the organizer.
- `OrganizerEventArrayAdapter organizerEventArrayAdapter`: Adapter for displaying the event list in a `ListView`.
- `String deviceId`: Unique identifier for the organizer's device.

### **Methods**
- `addFacility(Facility facility)`: Adds a new facility to Firestore and associates it with the organizer.
- `updateFacility()`: Updates the details of an existing facility in Firestore.
- `onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)`: Inflates the fragment's layout.
- `onViewCreated(View view, Bundle savedInstanceState)`: Initializes UI components, Firestore references, and listens for real-time updates to the organizer's data.
- `onDestroyView()`: Cleans up the binding when the fragment's view is destroyed.

---

# Organizer

## Organizer
| **Responsibilities**                                                                                     | **Collaborators** |
| --------------------------------------------------------------------------------------------------------- | ----------------- |
| Represents an event organizer, storing their user ID, associated facility, and list of events they manage. | `Facility`, `Event` |

### **Attributes**
- `String userId`: Unique identifier for the organizer.
- `String facilityId`: Identifier for the facility associated with the organizer.
- `ArrayList<String> events`: List of event IDs managed by the organizer.

### **Methods**
- `Organizer(String userId)`: Constructor that initializes the organizer with a user ID, an empty event list, and no facility.
- `String getUserId()`: Returns the user ID of the organizer.
- `String getFacilityId()`: Returns the facility ID associated with the organizer.
- `void setFacilityId(String facilityId)`: Sets the facility ID for the organizer.
- `ArrayList<String> getEvents()`: Returns the list of event IDs managed by the organizer.

---