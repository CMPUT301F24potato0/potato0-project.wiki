* [Link to home page](https://github.com/CMPUT301F24potato0/potato0-project/wiki)


| AdminFacilityDetailsFragment | Collaborators |
| :---: | :---: |
| Manage the facility details UI fragment for the admin. | AdminFacilitiesFragment|
| Display and update facility details.e and store notification settings | FacilityModel |
| | Firebase Firestore |

___

| AdminGenericFragment | Collaborators
| :---: | :---: |
| Provide a generic fragment structure for admin-related tasks.| AdminImagesFragment|
| Serve as a template or superclass for specific admin fragments.|AdminUsersFragment|

___

| Admin Class | Collaborators |
| :---: | :---: |
|Can delete events | Events |
|Can remove profiles | Firebase Services |
|Can remove images and QR codes ||
|Can remove facilities ||
___



| Event class| Collaborators |
| :--: | :--: |
| Manages and stores event details and poster image | User |
| Contains waitlist, waitlist capacity and event capacity | Organizer |
| Manages event statuses (open, closed, completed) | ImageHandler |
| Contains the information of waitlisted entrants | QRLibrary|
| Allows organizer to accept or deny a selected entrant manually |LotterySystem |
| Allows entrant to accept or deny invitation ||

| Event back page |
| :--: |
| Event details include event description, facility, and QR code|

___

| QRLibrary class | Collaborators |
| :--: | :--: |
| External library for handling QR code generation and scanning ||

___

| ImageHandler class | Collaborators |
| :--: | :--: |
| Handles gets and sets for images | User |
|| Event |

___

| FirebaseService class | Collaborators |
| :--: | :--: |
| Handles reads and writes to the database | User |
| Handles popup notifications sent from the database | Organizer |
| Handles geolocation services | Event |
|| Admin |


___

| LotterySystem class | Collaborators |
| :--: | :--: |
| Executes the lottery algorithm by sampling a specified amount of waitlisted entrants | Event |
| Manages the selection and reselection of entrants | User |

___

| AvatarImageGenerator class | Collaborators |
| :--: | :--: |
| Generates default profile pictures for users | User |

___
