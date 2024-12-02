### Meeting Notes

---
#### **November 27th Meeting**

**Topics Discussed:**
- **Updating UI**: Getting our in app UI to look more like our mockups
- **Notifications**: Getting notifications to show up in app and link to the event
- **Maps**: Showing where users are on the map

**Resolutions:**
1. Some notification user stories are not fulfilled yet, need to be done
2. Maps are complete
---

#### **November 4th Meeting**

**1. Event List View:**
- Add two buttons at the top: one for personal events and one for organizer events.
- For now, hard-code the values (no dynamic handling needed).
- If the organizer button is selected, display events associated with the organizer. Clicking on an event should take the user to the event view page, which will have buttons to show event details and lists.
- Add a flag to track if the user is enrolled in the event. For now, only allow access to certain buttons if the flag is set (handling to be done later).

**2. Create All Events View:**
- Add a page for creating events. Upon clicking an event, show event details with options to cancel (return to the previous page) or delete the event.
- If time permits, later integrate this into the organizer event view page.

**3. Events Page:**
- Add a “Create Event” button that links to the facility profile page for creating or editing events.

---

#### **November 1st Meeting**

**Event Fragments Overview:**
- **Event Fragment**: Accessible via the nav bar and button.
- **Event Create Fragment**: Currently unused, no navigation.
- **Home Fragment**: Base page, accessible via nav bar.
- **Login Fragment**: Appears at startup, then disappears (full lifecycle).
- **Notification Fragment**: Not implemented, but intended to link from the profile fragment.
- **Profile Fragment**: Accessible via nav bar.
- **Test Fragment**: Accessible via nav bar.
- **Waiting List Menu Fragment**: Navigated to from the event page, shows various member types (cancelled, accepted, waitlisted).
- **Facility List Fragment**: Accessible from the admin fragment, but not yet implemented.

**Resolutions:**
1. Create a **Role** class to assign roles to users (admin, organizer, etc.).
2. Use an array to track user roles: 
   - Position 0: User
   - Position 1: Entrant and Organizer.
3. Implement an interface to handle user roles.

**Questions for the TA:**
- **QR Code on Poster**: How can we generate and link a QR code to the event poster? Should this be done at the time of upload or through an external program? How do we store and allow users to download the poster with the QR code?
  
**Thoughts for Later:**
- For scanned events, can we display a preview image in the event history (optional but possible)?
- What are the size limits for event posters (both max and min)? What file types are supported, and what user actions are required to view the event details?
- For past events, load a set number of events (e.g., 5) and implement a "load more" option to fetch additional events from Firebase. Events should be displayed in a queue format, where older events are replaced by new ones when scanned.
- For admin event lists, allow admins to click on an entity to edit and save the fields.

**Questions:**
- When leaving a fragment with data, does the data get cleared from memory, or does it remain in the system? Do we need to handle memory freeing explicitly?
- What’s the difference between activities and fragments?

---

#### **October 30th Meeting**

- **Inbox on Home Screen**: Added an inbox that links to the notification page, where users can accept or decline notifications.
  
- **Waitlist Implementation**: Transition from a `List<User>` to a more robust waiting list model, passing data through to all necessary fragments.
  
- **Device Info**: Use `getDeviceId` to fetch device-related data from Firebase instead of loading user data directly. This approach may change to store device information statically in the user profile.

- **Focus Areas**: Concentrate on implementing functionality within the main app, ensuring that all work can be done on a fresh clone. Add comments in JavaDoc format, especially for new classes and their methods.

**Resolutions:**
1. **User and Event Data Handling**:
   - Create a **Role** class to define roles (admin, organizer, etc.).
   - Use arrays to manage user roles, where position 0 is for users and position 1 is for both entrants and organizers.
   - Implement an interface to handle role-related functionalities.

**Rephrasing for the TA**: 
- How should we handle the generation and inclusion of a QR code on event posters? Should this be done during upload or later in an external tool? How will we store and allow users to download the poster once generated?

**Thoughts for Later:**
- Can we display a preview image for scanned events in event history? What are the file size limits for event posters? What file types should be supported, and what actions should the user take to view the event details (other than the poster)?
- If handling past events, consider displaying a fixed number (e.g., 5) and using a "load more" button to fetch additional events from Firebase. Set up a queue so older events are replaced as new ones are scanned.
- Admins should be able to edit and save fields when viewing event details.

**Questions:**
- When data is stored in a fragment and the user navigates away, does the data persist or get freed automatically? 
- What’s the difference between activities and fragments?

---

#### **October 18th Meeting**

**Topics Discussed:**
- **Image Handling**: How can we manage image creation, deletion, and updates to ensure all views are consistently updated?
- **User and Event Data**: Clarified how user and event data should be handled in terms of structure and transitions (e.g., from waitlist to signup list).
- **Poster QR Code**: How to handle the addition of QR codes to posters. Should this be done at the time of poster upload, or later in a separate tool? How should we store and allow users to download the updated posters?
- **Firebase Data Handling**: Discussed whether to download large data sets and re-upload them or update parts of the data incrementally.
- **Event User Transitions**: Clarified where to store users within events and how to handle their transitions between the waitlist and signup lists (e.g., adding them to event-specific tables or appending an event ID).
- **Map API**: Discussed potential map APIs to use for event locations.

**Future Considerations:**
- Any design decisions (such as specific libraries chosen over alternatives) should be discussed in meetings to ensure smooth integration and alignment between different implementation strategies.

**Resolutions:**
1. **User and Event Data Handling**: Same as previous meetings:
   - Create a **Role** class.
   - Use arrays to track roles.
   - Implement an interface.

**Questions for the TA**:  
- How do we integrate the QR code on the event poster? Should this be handled during upload, or in an external program afterward? How do we store and allow the user to download it?


