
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


 Organizer         
| Responsibility| Collaborators |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

 Admin           
| Responsibility| Collaborators |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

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
