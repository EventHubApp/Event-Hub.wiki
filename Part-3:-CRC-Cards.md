# Facility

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

# Event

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

## Callback\<T>
| Responsibilities                                                   | Collaborators |
| ------------------------------------------------------------------ | ------------- |
| Defines a generic interface for handling the completion of an asynchronous task. |               |
| Provides a method `onComplete` to handle the result of the asynchronous task. |               |

