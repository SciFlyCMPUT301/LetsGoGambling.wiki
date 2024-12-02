**User**          
| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| Get and set device ID for user identification | Profile      |
| Get and set user name for profile management | Roles|
| Get and set user email and phone number for contact information   | User Manager|
| Get and set user location for geolocation-based services. | Event         |
| Manage roles: get roles, set roles, check if user has a role, add/remove roles| |
| Handle profile picture functionalities: generate, upload, set default, and update||
| Manage user participation in events ||


**Role**  
| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| Define and manage roles available in the system |User|
| Provide predefined constants for roles: entrant, admin, organizer | Roles|
| Ensure role-based access control for events and facilities | User Manager|
| | Event   |
| | Facility|


**User Manager** 
| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| Retrieve current user and their device ID, manage user profile data      |User
| Query and manage the facility associated with the current user, including determining existence| Roles|
| Retrieve and manage the user's events   | Facility
| Set and manage the current user's roles and permissions for the app| Event |
||Profile
|Handle geolocation updates for the current user||



**Facility(one to one to organizer)** 
| Responsibility | Collaborators |
| ---------------| ------------- |
| Manage facility data: name, id, address| Organizer |
| add and remove facility  |Event|


**Date**
| Responsibility | Collaborators |
| ---------------| ------------- |
| define day month year |Event|


**waitinglist**
| Responsibility | Collaborators |
| ---------------| ------------- |
| keep track of the "waiting list" stage|Event|
|keep track of signed up list, accepted list|User|
|and also the canceled list, waiting list's user IDs|Notification
| draw the lottery winners and replacement|OragnizerMenuFragment|
|define the maximum participant||


**OrganizerMenuFragment**
| Responsibility | Collaborators |
| ---------------| ------------- |
|navigate to the 4 list fragment|Event|
|allow organizers to draw the winners|User|
|allow organizers to draw replacement|Notification
|should also allow user to send notification|Facility|
|upload/update posters of the event |waitinglist|
|generate the QR code|QR code|


**Notification**
| Responsibility | Collaborators |
| ---------------| ------------- |
| Notification Delivery: send notification to entrants                                                         |Entrant  |
| Opt-Out Management: Allow entrants to opt out of receiving notifications                                     |Event    |
| Notification Types: Handle different types of notifications (selection results, event updates, cancellations)|OrganizerMenu Fragment|
| Sending notifications on behalf of organizers and admin| |



**QR code event generator**
| Responsibility | Collaborators |
| ---------------| ------------- |
| generate QR code, hash generation |QRcodeGenrator|
| show the result of QR code | Event|
||Oragnizer|


**Profile**
| Responsibility | Collaborators |
| ---------------| ------------- |
|Store entrant's personal details (name, email, phone number)|User|
|Manage notification, geolocation preferences for the entrant|Notification 
|Provide methods to retrieve and update profile details|Event



**Login**
| Responsibility | Collaborators |
| ---------------| ------------- |
|Display the login screen and manage the initial user login process|User|
|Retrieve the device ID and determine if the user is new or returning|UserManager|
|Navigate to the appropriate fragment based on user status and QR code scan||


**Event **
| Responsibility | Collaborators |
| ---------------| ------------- |
|allow organizer to create event with event details|User|
|Display a list of event, allow user to join and leave specific event|waitinglist| 
|display QR code, upload custom poster, generate default poster |QR code|
|update user roles, from entrant to organizer| Organizer|


**Admin**
| Responsibility | Collaborators |
| ---------------| ------------- |
|Delete and edit event, facility, images, users detail|Event
|Browse the event, facility, images, user details|Facility
||User, User Manager
||QRcode
