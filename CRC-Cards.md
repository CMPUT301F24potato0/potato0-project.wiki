| **AdminFacilityDetailsFragment** | **Collaborators** |
| :---: | :---: |
| Manage the facility details UI fragment for the admin. | AdminFacilitiesFragment |
| Display and update facility details. | FacilityModel |
|  | Firebase Firestore |

| **AdminGenericFragment** | **Collaborators** |
| :---: | :---: |
| Provide a generic fragment structure for admin-related tasks. | AdminFacilityDetailsFragment |
| Serve as a template or superclass for specific admin fragments. | AdminUsersDetailsFragment |

| **AdminImagesFragment** | **Collaborators** |
| :---: | :---: |
| Handle uploading and displaying images related to admin tasks. | Firebase Firestore |
| Provide UI and logic for image management. | AdminMainActivity |

| **AdminMainActivity** | **Collaborators** |
| :---: | :---: |
| Manage the main activity logic and navigation for the admin interface. | AdminUsersFragment |
| Serve as the entry point for admin-related tasks. | AdminEventsFragment |
|  | Firebase Firestore |
|  | AdminFacilitiesFragment|
|  | AdminImagesFragment|
|  | UserModel|

| **AdminUserDetailsFragment** | **Collaborators** |
| :---: | :---: |
| Display and update details of a specific user in the admin interface. | AdminGenericFragment |
| Provide UI interactions for editing user information. | AdminUsersFragment |
|  | Firebase Firestore |


| **AdminUsersFragment** | **Collaborators** |
| :---: | :---: |
| Manage a list of users for the admin to view and interact with. | AdminUserDetailsFragment |
| Provide UI for managing user actions (add/edit/delete). | AdminMainActivity |
|  | Firebase Firestore |

| **AdminEventDetailsActivity** | **Collaborators** |
| :---: | :---: |
| Display detailed information about a specific event for the admin. | AdminEventsFragment |
| Allow admins to view or edit event details. | Firebase Firestore |


| **AdminEventsFragment** | **Collaborators** |
| :---: | :---: |
| Manage and display a list of events for the admin to interact with. | AdminEventDetailsActivity |
| Provide UI for adding or modifying events. | Firebase Firestore |


| **AdminFacilitiesFragment** | **Collaborators** |
| :---: | :---: |
| Manage and display a list of facilities for the admin. | AdminFacilityDetailsFragment |
| Allow admins to view, add, or edit facility information. | AdminMainActivity |
|  | Firebase Firestore |

| **EventEntrantActivity** | **Collaborators** |
| :---: | :---: |
| Manage activities related to event entrants. | ProfileFragment |
| Display entrant information and manage their participation. | EventModel |
|  | geo_requirement_dialogue |
|  | subscribeToTopic |
|  | unsubscribeFromTopic |
|  | Firebase Firestore |

| **geo_requirement_dialog** | **Collaborators** |
| :---: | :---: |
| Handle geolocation requirements for events. | EventEntrantActivity |
| Display dialog to manage geolocation-based participation. | Firebase Firestore |

| **ProfileFragment** | **Collaborators** |
| :---: | :---: |
| Display and update user profile information. | AdminMainActivity |
| Manage user-related operations and data. | MainActivity |
|  |EventEntrantActivity|

| **qr_code_dialog** | **Collaborators** |
| :---: | :---: |
| Display QR code for event details or participation. | EventOrganizerActivity |

| **ScanFragment** | **Collaborators** |
| :---: | :---: |
| Provide QR code scanning functionality. | EventEntrantActivity |
| Handle scanned data for event participation. | MainActivity |
|  | Firebase Firestore |

| **WaitlistedEventsFragment** | **Collaborators** |
| :---: | :---: |
| Display and manage events where the user is on the waitlist. | MainActivity |
| Allow users to leave or view waitlist details. | subscribeToTopic |
|  | Firebase Firestore |


| **EventModel** | **Collaborators** |
| :---: | :---: |
| Represent event data, including details and participant lists. | EventOrganizerActivity |
| Manage event operations like enrollment, waitlisting, and invitations. | EventEntrantActivity |


| **EventsArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt event data for display in a list view. | FacilityFragment |
| Manage event-specific UI in lists. | Firebase Firestore |

| **FacilityArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt facility data for display in a list view. | FacilityModel |
| Manage facility-specific UI in lists. | Firebase Firestore |

| **FacilityModel** | **Collaborators** |
| :---: | :---: |
| Represent facility data, including details and capacity. | Firebase Firestore |
| Manage facility operations like creation and updates. | FacilityFragment |

| **RemoteUserRef** | **Collaborators** |
| :---: | :---: |
| Represent a lightweight reference to a user for lists. | EventOrganinzerActivity|
| Store basic user information for events. | Firebase Firestore |
|  |MainActivity|

| **UserArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt user data for display in a list view. | UserModel |
| Manage user-specific UI in lists. | Firebase Firestore |

| **UserModel** | **Collaborators** |
| :---: | :---: |
| Represent user data, including profile and notifications. | Firebase Firestore |
| Manage user operations like profile updates and event actions. | EventModel |

| **FcmNotificationSender** | **Collaborators** |
| :---: | :---: |
| Handle the sending of notifications via Firebase Cloud Messaging. | SendNotification |
|  | Firebase Firestore |

| **NotificationFragmentAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt notification data for display in a list view. | NotificationsFragment |
| Manage notification-specific UI. | Firebase Firestore |

| **NotificationsFragment** | **Collaborators** |
| :---: | :---: |
| Display and manage notifications for the user. | NotificationFragmentAdapter |
| Allow users to interact with notifications (e.g., mark as read). | MainActivity |
|  | Firebase Firestore |

| **PushNotificationService** | **Collaborators** |
| :---: | :---: |
| Handle the delivery of push notifications to the device. | SendNotification |
|  | Firebase Firestore |

| **SendNotification** | **Collaborators** |
| :---: | :---: |
| Manage sending custom notifications to users. | PushNotificationService |
| Allow targeting of specific users or groups. | FcmNotificationSender |
|  | SendNotificationDialog |
|  | EventWaitlistActivity |
|  | ChosenListActivity |
|  | Firebase Firestore |

| **SendNotificationDialog** | **Collaborators** |
| :---: | :---: |
| Display a dialog for sending notifications to users or groups. | SendNotification |
| Allow the customization and confirmation of notifications. | Firebase Firestore |
|  | ChosenListActivity |
|  | EventWaitlistActivity |
|  | InvitedlistActivity |
|  | EnrolledlistActivity |


| **SubscribeToTopic** | **Collaborators** |
| :---: | :---: |
| Manage subscription of users to notification topics. | Firebase Firestore |
| Allow grouping of users for targeted notifications. | EventEntrantActivity |
|  | WaitlistedEventsFragment |

| **UnsubscribeFromTopic** | **Collaborators** |
| :---: | :---: |
| Manage unsubscription of users from notification topics. | Firebase Firestore |
| Allow users to opt out of specific notifications. | EventEntrantActivity |


| **CancelledListActivity** | **Collaborators** |
| :---: | :---: |
| Display a list of users who have canceled their participation in an event. | CancelledListArrayAdapter |
| Provide options for managing canceled participants. | EventOrganizerActivity |
|  |SendNotificationDialog|
|  |Firebase Firestore|

| **CancelledListArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt canceled user data for display in a list view. | CancelledListActivity |
| Manage UI representation of canceled participants. | Firebase Firestore |

| **ChosenEntrantsAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt chosen entrant data for display in a list view. | ChosenListActivity |
| Manage UI representation of chosen participants. | Firebase Firestore |

| **ChosenListActivity** | **Collaborators** |
| :---: | :---: |
| Display a list of chosen participants for an event. | ChosenEntrantsAdapter |
| Provide options for interacting with chosen participants. | Firebase Firestore |
|  | EventOrganizerActivity |
|  | SendNotificatonDialog |

| **CreateEventDialogueFragment** | **Collaborators** |
| :---: | :---: |
| Display a dialog for creating or editing event details. | facilityFragment |
| Allow customization of event parameters (e.g., title, capacity). | Firebase Firestore |

| **EnrolledListActivity** | **Collaborators** |
| :---: | :---: |
| Display a list of enrolled participants for an event. | EnrolledListArrayAdapter |
| Allow the organizer to interact with enrolled participants. | Firebase Firestore |
|  | EventOrganizerActivity |
|  | SendNotificatonDialog |

| **EnrolledListArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt enrolled participant data for display in a list view. | EnrolledListActivity |
| Manage UI representation of enrolled participants. | Firebase Firestore |

| **EventOrganizerActivity** | **Collaborators** |
| :---: | :---: |
| Manage organizer-specific tasks for an event. | qr_code_dialogue |
| Provide UI to interact with event participants and details. | Firebase Firestore |
|  | EventWaitlistActivity |
|  | InvitedListActivity |
|  | CancelledListActivity |
|  | EnrolledListActivity |
|  | EventModel|
|  | FacilityFragment |
|  | RemoteUserRef |
|  | UserModel |

| **EventWaitlistActivity** | **Collaborators** |
| :---: | :---: |
| Display and manage the event waitlist. | EventOrganizerActivity |
| Provide functionality to draw samples from the waitlist. | Firebase Firestore |
|  | SendNotificationDialog |
|  | SendNotification |
|  | WaitlistEventAdapter |
|  | ChosenListActivity |

| **FacilityDetailsDialogueFragment** | **Collaborators** |
| :---: | :---: |
| Display a dialog to create or edit facility details. | FacilityFragment |
| Allow customization of facility parameters. | Firebase Firestore |

| **InvitedListActivity** | **Collaborators** |
| :---: | :---: |
| Display a list of users invited to an event. | InvitedListArrayAdapter |
| Provide options for interacting with invited participants. | EventOrganizerActivity |
|  | SendNotificationDialog|

| **InvitedListArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt invited participant data for display in a list view. | InvitedListActivity |
| Manage UI representation of invited participants. | Firebase Firestore |

| **LotterySystem** | **Collaborators** |
| :---: | :---: |
| Perform random selection of entrants from a list. | ChosenListActivity |
| Handle sampling logic for event lotteries. | Firebase Firestore |

| **NumberPickerDialogFragment** | **Collaborators** |
| :---: | :---: |
| The user can select a specific number of people for sampling | ChosenListActivity  |
| based on their choice | Firebase Firestore |

| **FacilityFragment** | **Collaborators** |
| :---: | :---: |
| Manage facilities associated with the current user. | FacilityDetailsDialogueFragment |
| Display a list of events linked to a facility. | Firebase Firestore |
|  | CreateEventDialogueFragment |
|  | EventsArrayAdapter |
|  | FacilityModel |
|  | EventsOrganizerActivity |
|  | MainActivity |

| **MainActivity** | **Collaborators** |
| :---: | :---: |
| Serve as the main entry point for the app. | UserModel |
| Manage navigation and user authentication. | RemoteUserRef |
|  | FacilityFragment |
|  | NotificationFragment |
|  | WaitlistedEventsFragment |
|  | ProfileFragment |
|  | ScanFragment |


