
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
| define day month year |Event|





 Entrant (subclass of user)     
| Responsibility                                   | Collaborators |
| -------------------------------------------------| ------------- |
| join/leave the event waiting list                | Event         |
| receive notification of the lottery              | WaitingList   |
| after selected to event: manage accept or decline| LotterySystem |
| Opt out of receiving notifications               |Notification  |
| View event details via QR code scanning          | User       |
| Be warned before joining waiting lists that require geolocation||


 Organizer (subclass of user)     
| Responsibility                    | Collaborators |
| ----------------------------------| ------------- |
| Create, update, and delete event  | Event         |
| Upload and manage event posters   | WaitingList  |
| View and manage entrants on waiting lists|LotterySystem|
| Initiate and monitor lottery drawings|Notification|
| Send notifications to entrants|QRCode System|
| viewing entrant locations         |ImageManager|
| handling geolocation settings|
|Create and manage facility profile|

 Admin           
| Responsibility| Collaborators |
| ------------- | ------------- |
| Remove events, profiles and images |QRCode System|
| manage hashed QR code data  | Event |
| Enforce app policies by removing violating facilities  | User  |
| Browse and manage all events, profiles, and images |ImageManager |
| handles the assignment of roles to users|    |
| remove users|   |

 Event          
| Responsibility| Collaborators |
| ------------- | ------------- |
| store event details: name, location, date, capacity, geolocation requirement | Organizer     |
| generate unique QR codes                          | WaitingList   |
| send notifications to the entrants                | LotterySystem |
| create event image                                | Notification  |
| Provide entrant data for viewing and management   | ImageManager  |
| geolocation requirement handling| |

 WaitingList         
| Responsibility| Collaborators |
| ------------- | ------------- |
|  Organizers Manage entrants: add or remove entrants from the waiting list | Event.      |
|  Enforce capacity constraints if set by the organizer          | Entrant     |
|  Provide entrant data for lottery selection                    | Notification|
|  Entrants can join and leave the waiting list                  |Organizer|
|  handling geolocation requirements |  |

LotterySystem          
| Responsibility | Collaborators |
| ---------------| ------------- |
| Random Selection: Randomly select a specified number of entrants from the waiting list | WaitingList|
| Configuration: Allow organizers to specify the number of participants to select.       | Event      |
| Re-select entrants when previously selected entrants decline or cancel                |Entrant    |
| Notify selected entrants|  |

Notification
| Responsibility | Collaborators |
| ---------------| ------------- |
| Notification Delivery: send notification to entrants                                                         |Entrant  |
| Opt-Out Management: Allow entrants to opt out of receiving notifications                                     |Event    |
| Notification Types: Handle different types of notifications (selection results, event updates, cancellations)|Organizer|
| Sending notifications on behalf of organizers and admin| |

QRCode System
| Responsibility | Collaborators |
| ---------------| ------------- |
| QR Code Generation|Event               |
| QR Code Scanning  |Entrant             |
| Store hashed QR code data  |Organizer           |
| Provide event access via QR code  |FirebaseIntegration|


ImageManager
| Responsibility | Collaborators |
| ---------------| ------------- |
| Image Management: Store, retrieve, update, and delete                   |Event  |
| Administration: Allow administrators to remove images violating policies|Admin  |
| upload, upload event image                                              |User |
| generating default profile images based on profile name, collaborating with User |Organizer|

DeviceIdentification
| Responsibility | Collaborators |
| ---------------| ------------- |
| User Authentication: Identify entrants by their device without needing a username and password |Entrant|
|                                                                                                |User|
|                                                                                                |Admin|

FirebaseIntegration
| Responsibility | Collaborators |
| ---------------| ------------- |
| Data Storage |Event|
| Real-Time Updates |Entrant|
| Security: Manage authentication and access control for data|Organizer|
| data storage for QRCode System    |User     |
|     |QRScanner |
|     |ImageManager|
|     |FacilityProfile|
 

 
         


 

