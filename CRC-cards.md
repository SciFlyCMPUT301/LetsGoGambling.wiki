
 User           
| Responsibility                                             | Collaborators |
| ---------------------------------------------------------- | ------------- |
| store personal information:name, email.                    | Profile       |
| Manage profile: upload, update, or remove profile pictures;| Notification  |
| update personal information                                | Role          |
| Authenticate & identify: via device id                     | Event         |
| Role management: assign and manage user roles              | QRScanner     |


 Entrant(Subclass of User)           
| Responsibility                                   | Collaborators |
| -------------------------------------------------| ------------- |
|join/leave the event waiting list                 | Event         |
| receive notification of the lottery              | WaitingList   |
| after selected to event: manage accept or decline| LotterySystem |
|                                                  | Notification  |
|                                                  | Profile       |


 Organizer (Subclass of User)        
| Responsibility                    | Collaborators |
| ----------------------------------| ------------- |
| Create, update, and delete event  | Event         |
| Upload and manage event posters   | WaitingList  |
| View and manage entrants on waiting lists|LotterySystem|
| Initiate and monitor lottery drawings|Notification|
| Send notifications to entrants|QRCode|
|                                |ImageManager|

 Admin           
| Responsibility| Collaborators |
| ------------- | ------------- |
| Remove events, profiles, images, and hashed QR code data  | Event |
| Enforce app policies by removing violating facilities  | User  |
| Browse and manage all events, profiles, and images |ImageManager |
|                                                    |QRCode|

 Event          
| Responsibility| Collaborators |
| ------------- | ------------- |
| store event details:name, location,date,capacity  | Organizer     |
| generate unique QR codes                          | WaitingList   |
| send notifications to the entrants                | LotterySystem |
|                                                   | Notification  |
|                                                   | ImageManager  |

 WaitingList         
| Responsibility| Collaborators |
| ------------- | ------------- |
|  Manage entrants: add or remove entrants from the waiting list | Event.      |
|  Enforce capacity constraints if set by the organizer          | Entrant     |
|  Provide entrant data for lottery selection                    | Notification|
