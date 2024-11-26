| **AdminFacilityDetailsFragment** | **Collaborators** |
| :---: | :---: |
| Manage the facility details UI fragment for the admin. | AdminFacilitiesFragment |
| Display and update facility details. | FacilityModel |
|  | Firebase Firestore |

| **AdminGenericFragment** | **Collaborators** |
| :---: | :---: |
| Provide a generic fragment structure for admin-related tasks. | AdminImagesFragment |
| Serve as a template or superclass for specific admin fragments. | AdminUsersFragment |

| **AdminImagesFragment** | **Collaborators** |
| :---: | :---: |
| Handle uploading and displaying images related to admin tasks. | Firebase Firestore |
| Provide UI and logic for image management. | AdminGenericFragment |

| **AdminMainActivity** | **Collaborators** |
| :---: | :---: |
| Manage the main activity logic and navigation for the admin interface. | AdminUsersFragment |
| Serve as the entry point for admin-related tasks. | AdminEventsFragment |
|  | Firebase Firestore |

| **AdminUserDetailsFragment** | **Collaborators** |
| :---: | :---: |
| Display and update details of a specific user in the admin interface. | UserModel |
| Provide UI interactions for editing user information. | AdminUsersFragment |
|  | Firebase Firestore |

| **AdminUsersFragment** | **Collaborators** |
| :---: | :---: |
| Manage a list of users for the admin to view and interact with. | AdminUserDetailsFragment |
| Provide UI for managing user actions (add/edit/delete). | UserModel |
|  | Firebase Firestore |

| **AdminEventDetailsActivity** | **Collaborators** |
| :---: | :---: |
| Display detailed information about a specific event for the admin. | EventModel |
| Allow admins to view or edit event details. | AdminEventsFragment |
|  | Firebase Firestore |

| **AdminEventsFragment** | **Collaborators** |
| :---: | :---: |
| Manage and display a list of events for the admin to interact with. | AdminEventDetailsActivity |
| Provide UI for adding or modifying events. | EventModel |
|  | Firebase Firestore |

| **AdminFacilitiesFragment** | **Collaborators** |
| :---: | :---: |
| Manage and display a list of facilities for the admin. | AdminFacilityDetailsFragment |
| Allow admins to view, add, or edit facility information. | FacilityModel |
|  | Firebase Firestore |
