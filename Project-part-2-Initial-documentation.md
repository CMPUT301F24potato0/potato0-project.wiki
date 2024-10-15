# Documentations

This page links the initial planning for the product.

The documentation includes:

* [Product Backlog](https://github.com/orgs/CMPUT301F24potato0/projects/3)
* [UI mockups & Storyboard Sequences](#ui-mockups)
* [Story Points and Risk Levels](#story-points)
* [CRC Cards](#crc-cards)

***
# UI mock ups
## Admin
![Admin UI Mocks stories](https://github.com/user-attachments/assets/cbf1e12e-86d8-439e-a98a-edda3344b243)
# Stories
## User Stories:
![User Sequences](https://github.com/user-attachments/assets/e91bebc5-ba53-4f9f-9132-eaa8c164542e)
## Organizer Stories:
![Organizer Sequences](https://github.com/user-attachments/assets/5febf224-929d-44b7-9cb9-e746d4a5006a)
## Admin Stories:
![Admin Sequences](https://github.com/user-attachments/assets/3a2de857-fbd1-45d9-97ee-9741fce5766f)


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



# App Functionalities

## Story Points:

* Level 1 = easy to manage, doesn't take a big amount of time to fully implement (1-2 hours)

* Level 2 = moderate to manage, take a considerable amount of time to fully implement (2-4 hours)

* Level 3 = hard to manage, take a great amount of time to fully implement (4+ hours)

## Risk Level:

* Low = It is something not important that can improve the project experience

* Medium = It is function that improve greatly project experience but that not are essential to the project purpose

* High = It is essentially to the project purpose
