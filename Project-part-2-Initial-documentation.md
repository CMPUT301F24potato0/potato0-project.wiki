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

* Level 1 = easy to manage, doesn't take a big amount of time to fully implement

* Level 2 = moderate to manage, take a considerable amount of time to fully implement

* Level 3 = hard to manage, take a great amount of time to fully implement

## Risk Level:

* Low = It is something not important that can improve the project experience

* Medium = It is function that improve greatly project experience but that not are essential to the project purpose

* High = It is essentially to the project purpose


## User Stories:
### User side

* US 01.01.01 As an entrant, I want to join the waiting list for a specific event

* US 01.01.02 As an entrant, I want to leave the waiting list for a specific event

* US 01.02.01 As an entrant, I want to provide my personal information such as name, email and optional phone number in the app

* US 01.02.02 As an entrant I want to update information such as name, email and contact information on my profile

* US 01.03.01 As an entrant I want to upload a profile picture for a more personalized experience

* US 01.03.02 As an entrant I want remove profile picture if need be

* US 01.03.03 As an entrant I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet.

* US 01.04.01 As an entrant I want to receive notification when chosen from the waiting list (when I "win" the lottery)

* US 01.04.02 As an entrant I want to receive notification of not chosen on the app (when I "lose" the lottery)

* US 01.04.03 As an entrant I want to opt out of receiving notifications from organizers and admin

* US 01.05.01 As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up

* US 01.05.02 As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event

* US 01.05.03 As an entrant I want to be able to decline an invitation when chosen to participate in an event

* US 01.06.01 As an entrant I want to view event details within the app by scanning the promotional QR code

* US 01.06.02 As an entrant I want to be able to be sign up for an event by scanning the QR code

* US 01.07.01 As an entrant, I want to be identified by my device, so that I don't have to use a username and password

* US 01.08.01 As an entrant, I want to be warned before joining a waiting list that requires geolocation

### Organizer side

* US 02.01.01 As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app

* US 02.01.02 As an organizer I want to store hash data of the generated QR code in my database

* US 02.01.03 As an organizer, I want to create and manage my facility profile

* US 02.02.01 As an organizer I want to view the list of entrants who joined my event waiting list

* US 02.02.02 As an organizer I want to see on a map where entrants joined my event waiting list from.

* US 02.02.03 As an organizer I want to enable or disable the geolocation requirement for my event

* US 02.03.01 As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list

* US 02.04.01 As an organizer I want to upload an event poster to provide visual information to entrants

* US 02.04.02 As an organizer I want to update an event poster to provide visual information to entrants

* US 02.05.01 As an organizer I want to send a notification to chosen entrants to sign up for events

* US 02.05.02 As an organizer I want to set the system to sample a specified number of attendees to register for the event

* US 02.05.03 As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation

* US 02.06.01 As an organizer I want to view a list of all chosen entrants who are invited to apply

* US 02.06.02 As an organizer I want to see a list of all the cancelled entrants

* US 02.06.03 As an organizer I want to see a final list of entrants who enrolled for the event

* US 02.06.04 As an organizer I want to cancel entrants that did not sign up for the event

* US 02.07.01 As an organizer I want to send notifications to all entrants on the waiting list

* US 02.07.02 As an organizer I want to send notifications to all selected entrants

* US 02.07.03 As an organizer I want to send a notification to all cancelled entrants

### Admin Side

* US 03.01.01 As an administrator, I want to be able to remove events.

* US 03.02.01 As an administrator, I want to be able to remove profiles.

* US 03.03.01 As an administrator, I want to be able to remove images.

* US 03.03.02 As an administrator, I want to be able to remove hashed QR code data

* US 03.04.01 As an administrator, I want to be able to browse events.

* US 03.05.01 As an administrator, I want to be able to browse profiles.

* US 03.06.01 As an administrator, I want to be able to browse images.

* US 03.07.01 As an administrator I want to remove facilities that violate app policy


