| **1. AdminFacilityDetailsFragment** | **Collaborators** |
| :---: | :---: |
| Manage the facility details UI fragment for the admin. | AdminFacilitiesFragment |
| Display and update facility details. | FacilityModel |
|  | Firebase Firestore |

| **2. AdminGenericFragment** | **Collaborators** |
| :---: | :---: |
| Provide a generic fragment structure for admin-related tasks. | AdminImagesFragment |
| Serve as a template or superclass for specific admin fragments. | AdminUsersFragment |

| **3. AdminImagesFragment** | **Collaborators** |
| :---: | :---: |
| Handle uploading and displaying images related to admin tasks. | Firebase Firestore |
| Provide UI and logic for image management. | AdminGenericFragment |

| **4. AdminMainActivity** | **Collaborators** |
| :---: | :---: |
| Manage the main activity logic and navigation for the admin interface. | AdminUsersFragment |
| Serve as the entry point for admin-related tasks. | AdminEventsFragment |
|  | Firebase Firestore |

| **5. AdminUserDetailsFragment** | **Collaborators** |
| :---: | :---: |
| Display and update details of a specific user in the admin interface. | UserModel |
| Provide UI interactions for editing user information. | AdminUsersFragment |
|  | Firebase Firestore |

| **6. AdminUsersFragment** | **Collaborators** |
| :---: | :---: |
| Manage a list of users for the admin to view and interact with. | AdminUserDetailsFragment |
| Provide UI for managing user actions (add/edit/delete). | UserModel |
|  | Firebase Firestore |

| **7. AdminEventDetailsActivity** | **Collaborators** |
| :---: | :---: |
| Display detailed information about a specific event for the admin. | EventModel |
| Allow admins to view or edit event details. | AdminEventsFragment |
|  | Firebase Firestore |

| **8. AdminEventsFragment** | **Collaborators** |
| :---: | :---: |
| Manage and display a list of events for the admin to interact with. | AdminEventDetailsActivity |
| Provide UI for adding or modifying events. | EventModel |
|  | Firebase Firestore |

| **9. AdminFacilitiesFragment** | **Collaborators** |
| :---: | :---: |
| Manage and display a list of facilities for the admin. | AdminFacilityDetailsFragment |
| Allow admins to view, add, or edit facility information. | FacilityModel |
|  | Firebase Firestore |

| **10. EventEntrantActivity** | **Collaborators** |
| :---: | :---: |
| Manage activities related to event entrants. | EventModel |
| Display entrant information and manage their participation. | Firebase Firestore |

| **11. geo_requirement_dialog** | **Collaborators** |
| :---: | :---: |
| Handle geolocation requirements for events. | EventModel |
| Display dialog to manage geolocation-based participation. | Firebase Firestore |

| **12. MyBroadcastReceiver** | **Collaborators** |
| :---: | :---: |
| Listen for and handle system broadcast events. | None |

| **13. ProfileFragment** | **Collaborators** |
| :---: | :---: |
| Display and update user profile information. | UserModel |
| Manage user-related operations and data. | Firebase Firestore |

| **14. qr_code_dialog** | **Collaborators** |
| :---: | :---: |
| Display QR code for event details or participation. | EventModel |

| **15. ScanFragment** | **Collaborators** |
| :---: | :---: |
| Provide QR code scanning functionality. | EventModel |
| Handle scanned data for event participation. | Firebase Firestore |

| **16. WaitlistedEventsFragment** | **Collaborators** |
| :---: | :---: |
| Display and manage events where the user is on the waitlist. | EventModel |
| Allow users to leave or view waitlist details. | Firebase Firestore |

| **17. WaitlistEventAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt waitlist data for display in a list view. | EventModel |
| Manage event waitlist entries and their UI representation. | Firebase Firestore |

| **18. EventModel** | **Collaborators** |
| :---: | :---: |
| Represent event data, including details and participant lists. | Firebase Firestore |
| Manage event operations like enrollment, waitlisting, and invitations. | UserModel |

| **19. EventsArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt event data for display in a list view. | EventModel |
| Manage event-specific UI in lists. | Firebase Firestore |

| **20. FacilityArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt facility data for display in a list view. | FacilityModel |
| Manage facility-specific UI in lists. | Firebase Firestore |

| **21. FacilityModel** | **Collaborators** |
| :---: | :---: |
| Represent facility data, including details and capacity. | Firebase Firestore |
| Manage facility operations like creation and updates. | UserModel |

| **22. RemoteUserRef** | **Collaborators** |
| :---: | :---: |
| Represent a lightweight reference to a user for lists. | UserModel |
| Store basic user information for events. | Firebase Firestore |

| **23. UserArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt user data for display in a list view. | UserModel |
| Manage user-specific UI in lists. | Firebase Firestore |

| **24. UserModel** | **Collaborators** |
| :---: | :---: |
| Represent user data, including profile and notifications. | Firebase Firestore |
| Manage user operations like profile updates and event actions. | EventModel |

| **25. FcmNotificationSender** | **Collaborators** |
| :---: | :---: |
| Handle the sending of notifications via Firebase Cloud Messaging. | Firebase Firestore |

| **26. NotificationFragmentAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt notification data for display in a list view. | NotificationsFragment |
| Manage notification-specific UI. | Firebase Firestore |

| **27. NotificationsFragment** | **Collaborators** |
| :---: | :---: |
| Display and manage notifications for the user. | UserModel |
| Allow users to interact with notifications (e.g., mark as read). | Firebase Firestore |

| **28. PushNotificationService** | **Collaborators** |
| :---: | :---: |
| Handle the delivery of push notifications to the device. | Firebase Firestore |

| **29. SendNotification** | **Collaborators** |
| :---: | :---: |
| Manage sending custom notifications to users. | UserModel |
| Allow targeting of specific users or groups. | Firebase Firestore |

| **30. SendNotificationDialog** | **Collaborators** |
| :---: | :---: |
| Display a dialog for sending notifications to users or groups. | UserModel |
| Allow the customization and confirmation of notifications. | Firebase Firestore |

| **31. SubscribeToTopic** | **Collaborators** |
| :---: | :---: |
| Manage subscription of users to notification topics. | Firebase Firestore |
| Allow grouping of users for targeted notifications. | UserModel |

| **32. UnsubscribeFromTopic** | **Collaborators** |
| :---: | :---: |
| Manage unsubscription of users from notification topics. | Firebase Firestore |
| Allow users to opt out of specific notifications. | UserModel |

| **33. CancelledListActivity** | **Collaborators** |
| :---: | :---: |
| Display a list of users who have canceled their participation in an event. | EventModel |
| Provide options for managing canceled participants. | Firebase Firestore |

| **34. CancelledListArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt canceled user data for display in a list view. | EventModel |
| Manage UI representation of canceled participants. | Firebase Firestore |

| **35. ChosenEntrantsAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt chosen entrant data for display in a list view. | EventModel |
| Manage UI representation of chosen participants. | Firebase Firestore |

| **36. ChosenListActivity** | **Collaborators** |
| :---: | :---: |
| Display a list of chosen participants for an event. | EventModel |
| Provide options for interacting with chosen participants. | Firebase Firestore |

| **37. CreateEventDialogueFragment** | **Collaborators** |
| :---: | :---: |
| Display a dialog for creating or editing event details. | EventModel |
| Allow customization of event parameters (e.g., title, capacity). | Firebase Firestore |

| **38. EnrolledListActivity** | **Collaborators** |
| :---: | :---: |
| Display a list of enrolled participants for an event. | EventModel |
| Allow the organizer to interact with enrolled participants. | Firebase Firestore |

| **39. EnrolledListArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt enrolled participant data for display in a list view. | EventModel |
| Manage UI representation of enrolled participants. | Firebase Firestore |

| **40. EventOrganizerActivity** | **Collaborators** |
| :---: | :---: |
| Manage organizer-specific tasks for an event. | EventModel |
| Provide UI to interact with event participants and details. | Firebase Firestore |

| **41. EventWaitlistActivity** | **Collaborators** |
| :---: | :---: |
| Display and manage the event waitlist. | EventModel |
| Provide functionality to draw samples from the waitlist. | Firebase Firestore |

| **42. FacilityDetailsDialogueFragment** | **Collaborators** |
| :---: | :---: |
| Display a dialog to create or edit facility details. | FacilityModel |
| Allow customization of facility parameters. | Firebase Firestore |

| **43. InvitedListActivity** | **Collaborators** |
| :---: | :---: |
| Display a list of users invited to an event. | EventModel |
| Provide options for interacting with invited participants. | Firebase Firestore |

| **44. InvitedListArrayAdapter** | **Collaborators** |
| :---: | :---: |
| Adapt invited participant data for display in a list view. | EventModel |
| Manage UI representation of invited participants. | Firebase Firestore |

| **45. LotterySystem** | **Collaborators** |
| :---: | :---: |
| Perform random selection of entrants from a list. | EventModel |
| Handle sampling logic for event lotteries. | Firebase Firestore |

| **46. FacilityFragment** | **Collaborators** |
| :---: | :---: |
| Manage facilities associated with the current user. | FacilityModel |
| Display a list of events linked to a facility. | Firebase Firestore |

| **47. MainActivity** | **Collaborators** |
| :---: | :---: |
| Serve as the main entry point for the app. | UserModel |
| Manage navigation and user authentication. | Firebase Firestore |


