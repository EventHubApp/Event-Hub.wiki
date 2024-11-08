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