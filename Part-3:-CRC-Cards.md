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