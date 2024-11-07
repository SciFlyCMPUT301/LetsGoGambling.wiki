
 User           
| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| get device id, set device id, get user name, set user name | Profile      |
| get user email, set user email, get user phone number, | Roles|
| set user phone number, get user location     | User Manager|
| set user location, get roles, set roles to user | Event         |
| manage roles, check if user has/add/remove role | |
|profile pictures management, generate, upload profile photo|

Role

| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| define different roles,|User
| entrant, admin, organizer  | Roles|
|  | User Manager
| | Event         |

User Manager

| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| retrieve current user, current user's device id| Profile      |User
| finds the user's facility, determine if user has the facility | Roles|
| manage the current user related events,   | Facility
| identify if the current user is organizer| Event         |

Main activity?

Location
| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| define longitude, latitude, address    |User
|   | Facility
| | Event         |

Facility(one to one to organizer)
| Responsibility | Collaborators |
| ---------------| ------------- |
| Manage facility data, address, organizer, event related to this facility|Organizer |
| add remove facility from the current facility |Event|

 Date
| Responsibility | Collaborators |
| ---------------| ------------- |
| define day month year |Event|

waitinglist 
| Responsibility | Collaborators |
| ---------------| ------------- |
| keep track of the "waiting list" stage|Event|
|keep track of signed up list, accepted list|User|
|and also the canceled list, waiting list's user IDs|Notification
| draw the lottery winners and replacement|Facility|
|define the maximum participant||

OrganizerMenuFragment 

| Responsibility | Collaborators |
| ---------------| ------------- |
| navigate to the 4 list fragment|Event|
|allow organizers to draw the winners|User|
|allow organizers to draw replacement|Notification
|should also allow user to send notification|Facility|
||waitinglist|

ViewAcceptedListFragment 

| Responsibility | Collaborators |
| ---------------| ------------- |
| allow organizer to view the user ids |Event|
|has been selected for the event |User|


ViewSignedListFragment 

| Responsibility | Collaborators |
| ---------------| ------------- |
| allow organizer to view the user ids |Event|
|has been signed for the event |User|

ViewWaitingListFragment
| Responsibility | Collaborators |
| ---------------| ------------- |
| allow organizer to view the user ids |Event|
|has been added to the waiting list of the event |User|

ViewCanceledListFragment
| Responsibility | Collaborators |
| ---------------| ------------- |
| allow organizer to view the user ids |Event|
|has been selected but didn't signed up|User|



 Entrant (subclass of user)     
| Responsibility                                   | Collaborators |
| -------------------------------------------------| ------------- |
| join/leave the event waiting list                | Event         |
| receive notification of the lottery              | WaitingList   |
| after selected to event: manage accept or decline| LotterySystem |
| Opt out of receiving notifications               |Notification  |
| View event details via QR code scanning          | User       |
| Be warned before joining waiting lists that require geolocation||




 

Notification (haven't implemented) 
| Responsibility | Collaborators |
| ---------------| ------------- |
| Notification Delivery: send notification to entrants                                                         |Entrant  |
| Opt-Out Management: Allow entrants to opt out of receiving notifications                                     |Event    |
| Notification Types: Handle different types of notifications (selection results, event updates, cancellations)|Organizer|
| Sending notifications on behalf of organizers and admin| |



QR code event generator 
| Responsibility | Collaborators |
| ---------------| ------------- |
| generate QR code, hash generation |QRcodeGenrator|

 
         


 

