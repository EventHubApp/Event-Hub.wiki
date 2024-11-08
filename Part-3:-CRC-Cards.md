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

## OrganizerEventDetailsActivity

| **Responsibilities**                                                                                              | **Collaborators**               |
| ----------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Displays detailed information about an event for the organizer, such as name, date, location, description, and capacity details. | `FirebaseFirestore`, `Event`    |
| Retrieves and displays event data from Firestore using the event ID.                                              | Firestore `events` collection    |
| Allows navigation to a notifications screen (`OrganizerNotifications`) to view entrant details.                   | `OrganizerNotifications`         |
| Provides UI elements for editing the event (functionality to be implemented).                                     | None                             |
| Navigates back to the previous screen via the back button.                                                        | None                             |

### **Attributes**
- `ActivityOrganizerEventDetailsBinding binding`: Binds the UI components to the activity.
- `DocumentSnapshot document`: Holds the Firestore document for the current event.
- `String location`: The location of the event.
- `String date`: The date of the event.
- `String eventName`: The name of the event.
- `String time`: The time of the event.
- `Boolean usesGeolocation`: Indicates if the event uses geolocation.
- `String description`: The description of the event.
- `FirebaseFirestore db`: Firestore database instance.
- `String qrCodeValue`: The unique identifier for the event, obtained from the intent.
- `String deviceId`: The unique device ID of the organizer (retrieved using `Settings.Secure`).

### **Methods**
- `void onCreate(Bundle savedInstanceState)`: Initializes the activity, retrieves event data from Firestore, and populates UI elements with the event's details.
- `void onBackPressed()`: Handles the back button action to navigate to the previous screen.
- **Future Implementation Placeholder**: A method for editing the event (linked to `editEventButton` but not yet implemented).
- `void navigateToOrganizerNotifications()`: Opens the `OrganizerNotifications` activity with the current event's ID. (Linked to `entrantListButton`).

---

## **SignUpActivity**

| **Responsibilities**                                                                                   | **Collaborators**            |
| ------------------------------------------------------------------------------------------------------ | ---------------------------- |
| Provides a sign-up interface for new users, allowing them to input their name, email, and phone number. | `FirebaseFirestore`, `Profile` |
| Validates the user's input for name, email, and phone number.                                          | None                         |
| Saves the user's information to both the device (`SharedPreferences`) and Firestore.                  | `Firestore profiles` collection |
| Displays a success message upon successful sign-up.                                                   | None                         |
| Prevents navigation back to the sign-up screen after successful registration by finishing the activity. | None                         |

### **Attributes**
- `FirebaseFirestore db`: Firestore database instance.
- `CollectionReference usersRef`: Reference to the `profiles` collection in Firestore.
- **Binding and Input Fields**:
  - `SignUpActivityBinding binding`: Binds the UI components to the activity.
  - `EditText nameInput`: Input field for the user's name.
  - `EditText emailInput`: Input field for the user's email.
  - `EditText phoneInput`: Input field for the user's phone number.
- **Strings**:
  - `String name`: Stores the user's input for their name.
  - `String email`: Stores the user's input for their email.
  - `String phoneNumber`: Stores the user's input for their phone number.

### **Methods**
- `void onCreate(Bundle savedInstanceState)`: Initializes the activity, sets up UI elements, and assigns click listeners for sign-up actions.
- `private boolean validateInputs()`: Validates the user's inputs for name, email, and phone number. Returns `true` if inputs are valid, otherwise displays appropriate error messages.
- `private void saveUserInfoToDevice()`: Saves the user's information (name, email, phone) and a sign-up flag to `SharedPreferences`.
- `void saveUserInfoToFirebase()`: Saves the user's information as a `Profile` object to Firestore, using the device ID as the document ID.

---

## **UserEventNotifications**

| **Responsibilities**                                                                                         | **Collaborators** |
| ------------------------------------------------------------------------------------------------------------ | ----------------- |
| Represents notifications about events associated with a user.                                                | None              |
| Stores and provides access to details about an event, including its name, date, time, location, and event ID. | None              |

### **Attributes**
- `String name`: The name of the event.
- `String date`: The date of the event.
- `String time`: The time of the event.
- `String location`: The location of the event.
- `String eventId`: The unique identifier of the event.

### **Methods**
- `UserEventNotifications(String name, String date, String time, String location, String eventId)`: Constructor to initialize the event notification details.
- **Getters**:
  - `String getName()`: Returns the name of the event.
  - `String getDate()`: Returns the date of the event.
  - `String getTime()`: Returns the time of the event.
  - `String getLocation()`: Returns the location of the event.
  - `String getEventId()`: Returns the unique identifier of the event.

---

## **UserNotifications**

| **Responsibilities**                                                                                           | **Collaborators**                   |
| -------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Displays a list of event notifications for the user.                                                          | `FirebaseFirestore`                |
| Fetches the facility ID and location (city, country) associated with the user from Firestore.                  | Firestore `facilities` collection   |
| Retrieves the list of invited events for the user from Firestore and displays them.                            | Firestore `entrants` collection     |
| Fetches and displays event details such as name, date, time, and location.                                     | Firestore `events` collection       |
| Updates the UI with real-time changes in the user's invited events.                                            | `EventNotificationsArrayAdapter`    |

### **Attributes**
- `FirebaseFirestore db`: Firestore database instance.
- `CollectionReference eventsRef`: Reference to the `events` collection in Firestore.
- `CollectionReference entrantRef`: Reference to the `entrants` collection in Firestore.
- `CollectionReference organizersRef`: Reference to the `organizers` collection in Firestore.
- `CollectionReference facilitiesRef`: Reference to the `facilities` collection in Firestore.
- `ArrayList<UserEventNotifications> eventList`: List of event notifications to display.
- `EventNotificationsArrayAdapter adapter`: Adapter for binding event notifications to the ListView.

### **Methods**
- **Lifecycle Methods**:
  - `void onCreate(Bundle savedInstanceState)`: Initializes Firestore references, sets up the adapter, and begins fetching event notifications.
  
- **Fetching Methods**:
  - `void fetchFacilityIdAndInvitedEvents()`: Fetches the facility ID associated with the current user and proceeds to fetch invited events.
  - `void fetchFacilityLocationAndInvitedEvents(String deviceId, String facilityId)`: Retrieves the facility's location and fetches the user's invited events.
  - `void fetchInvitedEvents(String deviceId, String location)`: Retrieves the list of invited event IDs from the `entrants` collection for the current user.
  - `void fetchEventDetails(List<String> eventIds, String location)`: Fetches detailed event data for each invited event ID and adds it to the notification list.

- **Helper Methods**:
  - **Commentary**: Placeholder for logic related to accepting/declining invitations, updating event and entrant data accordingly.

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

# Fragment

## **AddFacilityFragment**

| **Responsibilities**                                                                                      | **Collaborators**                       |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Provides a dialog for creating or editing a facility, capturing details such as name, address, city, province, country, and postal code. | `Facility`, `AddFacilityDialogListener` |
| Initializes UI elements to display current facility details if editing an existing facility.             | None                                    |
| Validates user input for required fields (e.g., facility name, street address, city).                    | `Facility`                              |
| Calls methods in `AddFacilityDialogListener` to handle adding or updating a facility.                    | `AddFacilityDialogListener`             |

### **Attributes**
- `Facility facility`: Stores the facility object to edit or create.
- `Boolean isEdit`: Indicates if the dialog is in edit mode.
- `AddFacilityDialogListener listener`: Interface listener for handling add/update actions in the parent activity or fragment.

### **Methods**
- **Lifecycle Methods**:
  - `void onAttach(Context context)`: Attaches the dialog to its parent fragment or activity, ensuring it implements `AddFacilityDialogListener`.
  - `Dialog onCreateDialog(Bundle savedInstanceState)`: Initializes the dialog, binds UI elements, and sets up the validation and confirm button logic.

- **Helper Methods**:
  - `AddFacilityFragment(Facility facility, Boolean isEdit)`: Constructor to initialize a new instance with an existing facility for editing.
  - `AddFacilityFragment()`: Default constructor for creating a new facility.


---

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

## OrganizerCancelledFragment

| **Responsibilities**                                                                                         | **Collaborators**             |
| ------------------------------------------------------------------------------------------------------------ | ----------------------------- |
| Displays a list of entrants who have cancelled their participation in a specific event.                     | `Event`, `EntrantListsArrayAdapter` |
| Retrieves and processes the list of cancelled entrants from Firestore based on their device IDs.             | `FirebaseFirestore`           |
| Populates a `ListView` with the names of entrants who cancelled.                                             | `profiles` Firestore Collection |

### **Attributes**
- `ListView listViewEntrantsCancelled`: Displays the list of entrants who cancelled.
- `Event event`: The event for which the cancelled entrants are displayed.
- `FirebaseFirestore db`: Instance to interact with Firestore.
- `String ARG_EVENT`: Key to pass the event object to the fragment.

### **Methods**
- `OrganizerCancelledFragment()`: Default constructor for the fragment.
- `static OrganizerCancelledFragment newInstance(Event event)`: Factory method to create a new instance of the fragment with the event data.
- `void onCreate(Bundle savedInstanceState)`: Initializes the fragment and retrieves the passed event data.
- `View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)`: Sets up the UI, queries Firestore for entrant names, and updates the `ListView` with the retrieved data.

---

## OrganizerEnrolledFragment

| **Responsibilities**                                                                                         | **Collaborators**             |
| ------------------------------------------------------------------------------------------------------------ | ----------------------------- |
| Displays a list of entrants who are enrolled as finalists in a specific event.                              | `Event`, `EntrantListsArrayAdapter` |
| Retrieves and processes the list of enrolled finalists from Firestore based on their device IDs.             | `FirebaseFirestore`           |
| Populates a `ListView` with the names of entrants who are enrolled as finalists.                             | `profiles` Firestore Collection |

### **Attributes**
- `ListView listViewEntrantsEnrolled`: Displays the list of enrolled entrants.
- `Event event`: The event for which the enrolled entrants are displayed.
- `FirebaseFirestore db`: Instance to interact with Firestore.
- `String ARG_EVENT`: Key to pass the event object to the fragment.

### **Methods**
- `OrganizerEnrolledFragment()`: Default constructor for the fragment.
- `static OrganizerEnrolledFragment newInstance(Event event)`: Factory method to create a new instance of the fragment with the event data.
- `void onCreate(Bundle savedInstanceState)`: Initializes the fragment and retrieves the passed event data.
- `View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)`: Sets up the UI, queries Firestore for finalist names, and updates the `ListView` with the retrieved data.

---

## **OrganizerInvitedFragment**

| **Responsibilities**                                                                                          | **Collaborators**              |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| Displays a list of entrants who have been invited to an event.                                                | `Event`, `EntrantListsArrayAdapter` |
| Retrieves and displays the names of invited entrants from Firestore based on their device IDs.                | `FirebaseFirestore`             |
| Uses a `ListView` to display the names of the invited entrants.                                               | Android UI                     |

### **Attributes**
- `ListView listViewEntrantsInvited`: Displays the invited entrants.
- `Event event`: The current event containing the list of invited entrants.
- `FirebaseFirestore db`: Firestore instance for querying entrant data.
- `static final String ARG_EVENT`: Key for passing the event object as an argument.

### **Methods**
- `static OrganizerInvitedFragment newInstance(Event event)`: Factory method for creating a new instance of the fragment with the provided event object.
- `void onCreate(Bundle savedInstanceState)`: Initializes the fragment, retrieves Firestore instance, and sets the event object from arguments.
- `View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)`: 
  - Inflates the fragment's layout. 
  - Initializes the `ListView`. 
  - Queries Firestore for the invited entrants. 
  - Updates the adapter with retrieved entrant names.

---

## **OrganizerWaitlistFragment**

| **Responsibilities**                                                                                           | **Collaborators**         |
| -------------------------------------------------------------------------------------------------------------- | -------------------------- |
| Displays a list of entrants currently on the waitlist for a specific event.                                   | `FirebaseFirestore`, `Event` |
| Retrieves and displays entrant names from the Firestore database using their device IDs from the event's waitlist. | Firestore `profiles` collection |
| Uses `EntrantListsArrayAdapter` to populate the list view with entrant data.                                  | `EntrantListsArrayAdapter` |

### **Attributes**
- `ListView listViewEntrantsWaitlisted`: The `ListView` for displaying the waitlisted entrants.
- `Event event`: The current event whose waitlisted entrants are being displayed.
- `FirebaseFirestore db`: Firestore instance for querying entrant profiles.
- `String ARG_EVENT`: Key used to pass the `Event` object as an argument to the fragment.

### **Methods**
- `OrganizerWaitlistFragment()`: Default constructor for the fragment.
- `static OrganizerWaitlistFragment newInstance(Event event)`: Factory method for creating a new instance of the fragment, passing the `Event` object as an argument.
- `void onCreate(Bundle savedInstanceState)`: Initializes the fragment and retrieves the `Event` object from the arguments.
- `View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)`: Inflates the fragment layout, initializes the `ListView`, retrieves entrant profiles from Firestore, and populates the list view with entrant names.  
  - **Key Steps**:
    1. Retrieves the list of device IDs from the `Event`'s waitlisted field.
    2. Queries Firestore's `profiles` collection for each device ID to fetch entrant names.
    3. Updates the `EntrantListsArrayAdapter` with the retrieved names.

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

## OrganizerEventArrayAdapter

| **Responsibilities**                                                                                                   | **Collaborators**               |
| ---------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Custom `ArrayAdapter` to display and manage events in the Organizer's Events activity.                                | `Event`, `FirebaseFirestore`     |
| Displays event details such as name, date, time, address, description, and QR code.                                    | `BitMatrix`, `BarcodeEncoder`    |
| Provides a button to navigate to the Organizer Event Details activity.                                                 | `OrganizerEventDetailsActivity`  |
| Allows the organizer to select entrants for a lottery based on available slots.                                        | `FirebaseFirestore`, `Entrant`   |
| Retrieves facility details from Firestore and displays the associated address for each event.                          | Firestore `facilities` collection |

### **Attributes**
- `Context context`: The current context of the activity.
- `ArrayList<Event> events`: The list of events managed by the organizer.
- `FirebaseFirestore db`: Firestore database instance for retrieving and updating data.
- `CollectionReference facilitiesRef`: Firestore reference for facilities collection.
- `CollectionReference organizersRef`: Firestore reference for organizers collection.
- `CollectionReference eventsRef`: Firestore reference for events collection.
- `DocumentReference entrantsRef`: Firestore reference for entrants collection.

### **Methods**
- `OrganizerEventArrayAdapter(Context context, ArrayList<Event> events)`: Constructor to initialize the adapter with context and event data.
- `View getView(int position, View convertView, ViewGroup parent)`: Inflates and populates the custom layout with event details, including QR code and facility address.
- `BitMatrix deserializeBitMatrix(String data)`: Deserializes a string representation of a QR code into a `BitMatrix`.
- `void selectEntrantsForLottery(String eventID)`: Handles the selection of entrants for the lottery, updating Firestore with selected and unselected entrants.

---

## **OrganizerNotifications**

| **Responsibilities**                                                                                          | **Collaborators**                        |
| ------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Displays notifications for the organizer to view users categorized as waitlisted, invited, cancelled, and enrolled for a specific event. | `FirebaseFirestore`, `Event`, `Fragment` |
| Retrieves event details from Firestore using the provided event ID.                                           | Firestore `events` collection            |
| Manages navigation between fragments (`OrganizerWaitlistFragment`, `OrganizerInvitedFragment`, `OrganizerCancelledFragment`, `OrganizerEnrolledFragment`) based on tab selection. | Android `TabLayout`, `FragmentManager`   |
| Provides a back button to return to the previous screen.                                                     | None                                      |

### **Attributes**
- `FirebaseFirestore db`: Firestore instance for querying and managing event data.
- `CollectionReference eventRef`: Reference to the `events` collection in Firestore.
- `Event event`: The current event being managed by the organizer.
- `FrameLayout frameLayout`: Layout container for displaying fragments based on the selected tab.
- `TabLayout tabLayout`: Tab layout for switching between different categories (waitlist, invited, cancelled, enrolled).

### **Methods**
- `void onCreate(Bundle savedInstanceState)`: Initializes the activity, retrieves event data from Firestore, and sets up the tab layout for managing notifications.
- `void setupTabLayout()`: Configures the `TabLayout` to load the appropriate fragment when a tab is selected.
  - **Fragments Loaded:**
    - `OrganizerWaitlistFragment` for waitlisted users.
    - `OrganizerInvitedFragment` for invited users.
    - `OrganizerCancelledFragment` for cancelled users.
    - `OrganizerEnrolledFragment` for enrolled users.
- `void setupBackButton()`: Configures the back button to navigate to the previous screen.

---

# Profile

## **Profile**

| **Responsibilities**                                                                                     | **Collaborators** |
| -------------------------------------------------------------------------------------------------------- | ----------------- |
| Represents a user profile with basic information, including name, email, phone, and profile picture.    | None              |
| Generates a default profile picture with user initials if no picture is provided.                       | `Context`         |
| Saves profile picture data to local storage.                                                             | `File`, `Bitmap`, `Canvas` |

### **Attributes**
- `String name`: The user's name.
- `String email`: The user's email address.
- `String phone`: The user's phone number.
- `String profilePicturePath`: The file path for the profile picture.
- `boolean usingDefaultPicture`: Indicates if the user is using the default profile picture.
- `boolean adminNotifications`: Indicates if the user wants admin notifications.

### **Methods**
- `Profile()`: Default constructor for Firestore serialization.
- `Profile(String name, String phone, String email, Context context)`: Constructor that initializes a new profile and generates a default profile picture if a context is provided.
- `String getName()`: Retrieves the user's name.
- `void setName(String name, Context context)`: Updates the user's name and regenerates the profile picture if using the default picture.
- `String getEmail()`: Retrieves the user's email.
- `void setEmail(String email)`: Updates the user's email.
- `String getPhone()`: Retrieves the user's phone number.
- `void setPhone(String phone)`: Updates the user's phone number.
- `boolean getAdminNotifications()`: Retrieves the admin notifications setting.
- `void setAdminNotifications(boolean adminNotifications)`: Updates the admin notifications setting.
- `boolean isUsingDefaultPicture()`: Checks if the user is using the default profile picture.
- `void setUsingDefaultPicture(boolean usingDefaultPicture)`: Updates the `usingDefaultPicture` flag.
- `String getProfilePicturePath()`: Retrieves the file path of the profile picture.
- `void setProfilePicturePath(String profilePicturePath)`: Updates the file path for the profile picture.
- `String generateProfilePicture(String name, Context context)`: Generates a profile picture with the user's initials and saves it to local storage.
- `String getInitials(String name)`: Extracts and returns the initials from the user's name.
- `String saveBitmapAsImage(Bitmap bitmap, Context context, String name)`: Saves the generated bitmap image to the app's file directory and returns the file path.

---

## **ProfileActivity**

| **Responsibilities**                                                                                     | **Collaborators** |
| -------------------------------------------------------------------------------------------------------- | ----------------- |
| Manages the user's profile, allowing them to view and edit their information, such as name, email, phone, and profile picture. | `FirebaseFirestore`, `Profile` |
| Provides options to enable/disable admin notifications and update preferences in Firestore.             | `Firestore profiles` collection |
| Handles user interactions, such as editing profile information, changing profile pictures, and toggling notification preferences. | None              |
| Validates user inputs for profile fields to ensure proper formatting.                                   | None              |
| Updates the UI dynamically based on user actions or changes in Firestore.                              | None              |

### **Attributes**
- `FirebaseFirestore db`: Firestore database instance.
- `CollectionReference profilesRef`: Reference to the `profiles` collection in Firestore.
- `Profile profile`: The `Profile` object representing the user's data.
- `String userId`: Unique device ID for the user, retrieved from `Settings.Secure`.
- **UI Elements**:
  - `TextView usernameText`: Displays the user's name.
  - `EditText nameEditText`: Editable field for the user's name.
  - `EditText emailEditText`: Editable field for the user's email.
  - `EditText phoneEditText`: Editable field for the user's phone number.
  - `ImageView profilePhoto`: Displays the user's profile picture.
  - `ImageView backButton`: Navigates back to the previous screen.
  - `ImageView notificationsIcon`: Displays the status of admin notifications.
  - `Switch notificationsSwitch`: Toggles admin notifications on/off.
  - `Button editProfileButton`: Initiates profile editing mode.
  - `Button editPictureButton`: Opens a dialog to change the profile picture.
  - `Button confirmButton`: Confirms changes to the profile (visible only in edit mode).
  - `Button cancelButton`: Cancels changes to the profile (visible only in edit mode).
- **Constants**:
  - `int REQUEST_CODE_PICK_IMAGE`: Request code for the image picker activity.

### **Methods**
- `void onCreate(Bundle savedInstanceState)`: Initializes the activity, loads user data from Firestore, and sets up UI elements.
- `private void updateUIWithProfile()`: Updates the UI fields with data from the `Profile` object.
- `private void setFieldsEditable(boolean isEditable)`: Toggles editability of profile fields.
- `private boolean validateInputs()`: Validates user input for name, email, and phone fields.
- `private void updateProfilePicture(Uri imageUri)`: Updates the profile picture path in the `Profile` object and Firestore.
- `protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data)`: Handles the result of the image picker activity.
- `private void openImagePicker(ImageView selectedImageView)`: Opens the image picker to select a new profile picture.
- `private void showEditPictureDialog()`: Displays a dialog for selecting and updating the profile picture.
- Back button listener: Navigates back to the previous screen.
- Edit profile button listener: Enables edit mode for profile fields.
- Confirm button listener: Validates and saves profile changes to Firestore.
- Cancel button listener: Cancels editing and reverts changes to the original profile data.
- Notifications switch listener: Toggles admin notifications and updates Firestore.

---