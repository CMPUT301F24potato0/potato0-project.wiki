* [Link to home page](https://github.com/CMPUT301F24potato0/potato0-project/wiki)


| User Class | Collaborators |
| :---: | :---: |
| Manage and store user profile | FirebaseService |
| Manage and store notification settings | ImageHandler |
| Can join/unjoin waitlist of events | Event |
| Can accept/deny invitation to events | |

| User Back Page |
| :---: |
| User contains 2 ArrayList of Event Objects (one for each wait listed and enrolled events) |

___

| Organizer Class | Collaborators
| :---: | :---: |
| Manages and creates events| User|
| Can create facilities||

| Organizer back page |
| :--: |
| Inherits User class |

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

**Weekly Sprint**

**October 14 - October 20**

| Name | Plan to do |What's finish | Review |
| :---: | :---: | :---: | :---: |
| Edward| CRC cards and organizer sequences | CRC cards and organizer sequences are finish |  |
| Karan | UI storyboard | UI storyboard is complete |  |
| Maxim | Organizer sequences CRC cards | CRC cards and organizer sequences are finish |  |
| Maks | Organizer sequences | Organizer sequences are finish | |
| Victor | User sequences | User sequences are finish | |
| Rayu | admin sequences | admin sequences are complete | | 


**October 21 - October 27**

| Name | Plan to do |What's finish | Review |
| :---: | :---: | :---: | :---: |
| Edward| Organizer Stories 2.1.1 and 2.1.2 | |  |
| Karan | Organizer Stories 2.1.1 and 2.1.2  |  |  |
| Maxim | Organizer Stories 2.5.1, 2.7.1 and 2.7.2 |  |  |
| Maks | Organizer Stories 2.5.1, 2.7.1 and 2.7.2 |  | |
| Victor | User Stories 1.1.1, 1.1.2, 1.2.1 and 1.2.2 | 1.2.1, 1.2.2 Done | |
| Rayu | User Stories 1.1.1, 1.1.2, 1.2.1 and 1.2.2 | 1.2.1, 1.2.2 Done | | 
