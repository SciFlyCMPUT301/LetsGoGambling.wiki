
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
| join/leave the event waiting list                | Event         |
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

Lottery System          
| Responsibility | Collaborators |
| ---------------| ------------- |
| Random Selection: Randomly select a specified number of entrants from the waiting list | WaitingList |
| Configuration: Allow organizers to specify the number of participants to select.       | Event       |
|                                                                                        | Entrant     |

Notification System
| Responsibility | Collaborators |
| ---------------| ------------- |
| Notification Delivery: send notification to entrants                                                         |Entrant  |
| Opt-Out Management: Allow entrants to opt out of receiving notifications                                     |Event    |
| Notification Types: Handle different types of notifications (selection results, event updates, cancellations)|Organizer|

QR code System
| Responsibility | Collaborators |
| ---------------| ------------- |
| QR Code Generation|Event               |
| QR Code Scanning  |Entrant             |
|                   |Organizer           |
|                   |Firebase Integration|

Profile
| Responsibility | Collaborators |
| ---------------| ------------- |
|Personal Information Management: Store entrant's personal information and allow to update|Entrant|
|Profile Picture Handling: Upload, remove, and generate|ImageStorage|
|Authentication:Identify entrants by their device|DeviceIdentificationSystem|

         


 

