# Documentations

This page links the initial planning for the product.

The documentation includes:

* [Product Backlog](https://github.com/orgs/CMPUT301F24potato0/projects/3)
* [UI/UX mockups]()
* [Storyboard Sequences]()
* [CRC Cards](https://github.com/CMPUT301F24potato0/potato0-project/wiki/Project-part-2-Initial-documentation#crc-cards)

***
# CRC Cards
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

| Admin back page |
| :--: |
||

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

| QRLibrary back page |
| :--: |
||

___

| ImageHandler class | Collaborators |
| :--: | :--: |
| Handles gets and sets for images | User |
|| Event |

| ImageHandler back page |
| :--: |
||

___

| FirebaseService class | Collaborators |
| :--: | :--: |
| Handles reads and writes to the database | User |
| Handles popup notifications sent from the database | Organizer |
| Handles geolocation services | Event |
|| Admin |

| FirebaseService back page |
| :--: |
||

___

| LotterySystem class | Collaborators |
| :--: | :--: |
| Executes the lottery algorithm by sampling a specified amount of waitlisted entrants | Event |
| Manages the selection and reselection of entrants | User |


| LotterySystem back page |
| :--: |
||

___

| AvatarImageGenerator class | Collaborators |
| :--: | :--: |
| Generates default profile pictures for users | User |

| AvatarImageGenerator back page |
| :--: |
||




