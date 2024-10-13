
 User           
| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| store personal information:name, email.                    | User      |
| Manage profile: upload, update, or remove profile pictures;| Notification  |
| update personal information                                | DeviceIdentification |
| Authenticate & identify: via device id                     | Event         |
| Role management: assign and manage user roles              | QRCode System |


 Entrant       
| Responsibility                                   | Collaborators |
| -------------------------------------------------| ------------- |
| join/leave the event waiting list                | Event         |
| receive notification of the lottery              | WaitingList   |
| after selected to event: manage accept or decline| LotterySystem |
|                                                  | Notification  |
|                                                  | User       |


 Organizer       
| Responsibility                    | Collaborators |
| ----------------------------------| ------------- |
| Create, update, and delete event  | Event         |
| Upload and manage event posters   | WaitingList  |
| View and manage entrants on waiting lists|LotterySystem|
| Initiate and monitor lottery drawings|Notification|
| Send notifications to entrants|QRCode System|
|                                |ImageManager|

 Admin           
| Responsibility| Collaborators |
| ------------- | ------------- |
| Remove events, profiles, images, and hashed QR code data  | Event |
| Enforce app policies by removing violating facilities  | User  |
| Browse and manage all events, profiles, and images |ImageManager |
|                                                    |QRCode System|

 Event          
| Responsibility| Collaborators |
| ------------- | ------------- |
| store event details: name, location, date, capacity  | Organizer     |
| generate unique QR codes                          | WaitingList   |
| send notifications to the entrants                | LotterySystem |
| create event image                                | Notification  |
| list for organizer to view(chosen, cancelled, final joined entrants| ImageManager  |

 WaitingList         
| Responsibility| Collaborators |
| ------------- | ------------- |
|  Organizers Manage entrants: add or remove entrants from the waiting list | Event.      |
|  Enforce capacity constraints if set by the organizer          | Entrant     |
|  Provide entrant data for lottery selection                    | Notification|
|  Entrants can join and leave the waiting list                  |Organizer|

LotterySystem          
| Responsibility | Collaborators |
| ---------------| ------------- |
| Random Selection: Randomly select a specified number of entrants from the waiting list | WaitingList|
| Configuration: Allow organizers to specify the number of participants to select.       | Event      |
|                                                                                        | Entrant    |

Notification
| Responsibility | Collaborators |
| ---------------| ------------- |
| Notification Delivery: send notification to entrants                                                         |Entrant  |
| Opt-Out Management: Allow entrants to opt out of receiving notifications                                     |Event    |
| Notification Types: Handle different types of notifications (selection results, event updates, cancellations)|Organizer|

QRCode System
| Responsibility | Collaborators |
| ---------------| ------------- |
| QR Code Generation|Event               |
| QR Code Scanning  |Entrant             |
|                   |Organizer           |
|                   |FirebaseIntegration|


ImageManager
| Responsibility | Collaborators |
| ---------------| ------------- |
| Image Management: Store, retrieve, update, and delete                   |Event  |
| Administration: Allow administrators to remove images violating policies|Admin  |
| upload, upload event image                                              |User |
|                                                                         |Organizer|

DeviceIdentification
| Responsibility | Collaborators |
| ---------------| ------------- |
| User Authentication: Identify entrants by their device without needing a username and password |Entrant|
|                                                                                                |User|

FirebaseIntegration
| Responsibility | Collaborators |
| ---------------| ------------- |
| Data Storage |Event|
| Real-Time Updates |Entrant|
| Security: Manage authentication and access control for data|Organizer|
|     |User     |
|     |QRScanner |
|     |ImageManager|
|     |FacilityProfile|
 
FacilityProfile
| Responsibility | Collaborators |
| ---------------| ------------- |
| Profile Management: Store and manage organizer's facility information and Update facility details as needed|Event|
| Event Association: Associate events with the facility profile|Organizer|



 
         


 

