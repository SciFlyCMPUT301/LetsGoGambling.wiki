<img width="1024" alt="entry screen " src="https://github.com/user-attachments/assets/74b0ca2b-a91f-4837-af68-34c202904e66">

1. **Home Screen**:
   - The main screen of the app, with the EVENTO logo.
   - Two possible paths from the home screen:
     - **Device not recognized**: Leads to the sign-up screen, indicating this is a new user on this device.
     - **Device recognized**: Leads to the existing user login screen if the device has already been associated with a user account.

2. **Sign-Up (First-time user)**:
   - If the device is not recognized, users are brought to the sign-up screen where they have the option to **Sign Up**.
   - This screen encourages new users to create an account for the first time.

3. **User (New User)**:
   - Once a user selects the **Sign Up** option, they are prompted to fill in their information.
   - The fields include **Full Name**, **Email Address**, and **Phone Number**.
   - There is also a toggle switch for **Notifications**, allowing users to decide if they want to receive notifications from the app.

4. **Correctness of Fields**:
   - After the user fills in their information, the app checks the correctness of the input.
   - If there is a **bad entry**, the user is prompted to correct their information.
   - If the information is **valid (good entry)**, the user is successfully signed up.

5. **Sign-Up to Login Confirmation**:
   - After successful sign-up, users are shown a confirmation screen thanking them for registering.
   - This screen prompts users to **login to continue** using the app.

6. **Existing Device (Recognized User)**:
   - If the device is already recognized (existing user), they are greeted with a welcome message, "Welcome back, [username]!".
   - From here, users are directed to the **User Start After Login Page**, where they can continue using the app without needing to sign in again.

<img width="880" alt="entrant view login" src="https://github.com/user-attachments/assets/9d8a9e8b-775a-495c-8dbd-59748e968872">

This is the user journey within the **EVENTO** app after a successful login, specifically for an entrant (a user who participates in events). Below is a detailed explanation of the flow:

1. **User Logged In**:
   - The user sees a welcome screen that greets them by their username, confirming they are successfully logged in.

2. **Entrant View Main Dashboard**:
   - Once logged in, the user is taken to the main dashboard or home screen, which lists available events.
   - The user can see:
     - **Search bar**: To look for specific events.
     - **Category filters**: Buttons like "Upcoming," "Participated," and other relevant categories.
     - **Event cards**: Events are listed with relevant details such as the title, a brief description, and an image for each event.

3. **Entrant Profile(Editable)**:
   - The user can navigate to their profile by selecting the profile section.
   - Here, the user can:
     - View their **Username**.
     - Edit their **Full Name**, **Email Address**, and **Phone Number**.
     - There are **Edit Profile** and **Save** options to update personal information.
   
4. **Event Details**:
   - When the user clicks on an event from the dashboard or event list, they are taken to the detailed event page.
   - The event page includes:
     - **Event Name** (e.g., "International Band Music Concert").
     - **Event Date**, **Time**, and **Location**.
     - **Event Description**: Providing more details about the event.
     - Users can interact with the event through options like **Like**, **Join**, and possibly share or save the event for later.

5. **Enrolled Events (Signed Up Events)**:
   - From the dashboard or the profile, the user can view events they've signed up for.
   - If there are no upcoming events, a message like **"No Upcoming Event"** is displayed.
   - Users can also explore new events through the **Explore Events** button, taking them back to the event list.

6. **Notifications(Yes/No)**:
   - The app also provides a notifications section where the user can see updates or reminders.
   - If there are no notifications, the user is shown a screen indicating **No Notifications**.

<img width="710" alt="organizer view " src="https://github.com/user-attachments/assets/7e3dbd8a-1b9b-41e2-a833-9d85acb6d8f7">

This is the user journey within the **EVENTO** app after a successful login, specifically for an Organizer (a user who creates and organizes the events). Below is a detailed explanation of the flow:

1. **USER - Logged In Screen**:
   - This screen welcomes the user by displaying a message that confirms they have successfully logged in.
   - It's designed to show the username and a message like "Welcome back, (username)! You are successfully logged in."
   - This appears to be the first screen the user sees upon logging into the app.

2. **Organizer Event List (Main Dashboard)**:
   - This screen shows a list of events that the organizer is managing.
   - The list contains event details such as the event date, time, title, and location.
   - The top of the screen has filters like "PRIVATE," "ONLINE," and "HYBRID" to help the user categorize or filter the events based on type.

3. **Organizer Profile**:
   - This screen seems to allow the event organizer to manage their profile details.
   - The fields include the facility name, email address, phone number, and additional fields (perhaps for more details).
   - There are two buttons at the bottom: **CANCEL** (to discard changes) and **DELETE** (possibly to delete the profile or specific details).

4. **Notifications**:
   - This screen is for organizer notifications.
   - It appears to be showing an empty state with a message indicating "No Notifications!" for the user at the moment but will add notifications as the app runs or people signup for events.


<img width="788" alt="admin view " src="https://github.com/user-attachments/assets/79560ab5-dd18-4e6e-ad50-b4d3fe36b833">


This is the user journey within the **EVENTO** app after a successful login, specifically for an admin. Below is a detailed explanation of the flow:

1. **Admin Profile (Editable)**:
   - This screen allows the admin to edit their profile information.
   - Fields like "Username," "Email," and "Phone Number" are present, allowing the admin to update their details.
   - There are **CANCEL** and **SAVE** buttons for discarding or saving changes to the profile.

2. **Admin Panels**:
   - This screen provides a dashboard with quick links to manage different sections of the app, including:
     - **EVENTS**:For managing or viewing events.
     - **USERS**:For app users 
     - **FACILITIES**:For managing locations or venues.
     - **IMAGES**:For managing media or images related to events or user profiles.

3. **Recent Changes**:
   - This panel shows the admin a log or history of recent activities within the system.
   - In the current state, the screen shows "No recent activity," indicating nothing has been logged or modified recently.

4. **Menu (Admin Side Navigation)**:
   - This is the admin’s side menu, providing options such as:
     - **My Profile**: Takes the admin to their profile page.
     - **Messages**For communication or notifications within the app.
     - **Event Calendar**:A view for the admin to see upcoming events.
     - **Sign Out**: A button to log out of the admin session.

5. **User Logged-In Screen (Admin)**:
   - Similar to the regular user log-in confirmation screen, but in this case, the user is the admin.
   - Displays a "Welcome back" message confirming the admin's successful login.

![image](https://github.com/user-attachments/assets/ec996c78-fa90-4b6c-86f6-0bdf40af41ee)

Here’s a breakdown of each panel and its features in the "Organiser View" flow:

1. **Create Facility** (Top left):
   - Allows the user to create a facility by entering the facility's name, location, and description.
   - A “Create” button confirms the facility’s creation and adds it to the list of available facilities.

2. **Organizer Events** (Middle left):
   - Displays a list of events created by the organiser, showing their names and key details such as dates and locations.
   - The organiser can create a new event using the "Create Event" button at the bottom.

3. **Create Event** (Bottom left):
   - Enables the organiser to create a new event by filling in fields like the event name, time, date, and description.
   - A “Create” button at the bottom finalizes the event creation.

4. **Event Click** (Middle center):
   - After clicking on an event, this screen displays details for that specific event.
   - It shows options like viewing the event poster, generating a QR code, and reviewing waitlisted or submitted users.
   - Provides access to lists of registered users and a button to copy the event URL for sharing.

5. **Waitlisted Members** (Top right):
   - Shows a map or location view of the event with a list of members currently on the waitlist.

6. **Waitlisted Members List** (Middle right):
   - Displays a detailed list of members who are waitlisted for the event.
   - Likely allows the organiser to manage or accept these members into the event.

7. **Elected Members** (Middle far right):
   - Shows a list of members who have been elected to participate in the event.

8. **Accepted/Cancelled Members Panel** (Bottom right):
   - Displays a list of accepted or cancelled members for the event.

9. **Member Detail/Profile Panel** (Bottom far right):
   - Displays an individual member’s profile, showing their name and any other relevant details.
   - Provides a textbox for additional communication or comments, and buttons for approving or rejecting the member's participation.

This organiser flow manages events and members, allowing the creation, management, and monitoring of attendees for specific events.

![image](https://github.com/user-attachments/assets/91548609-572e-4929-82b6-263e52c99c76)

Here’s a breakdown of each panel and its features in the "Admin View" flow:

1. **Admin Dashboard** (Bottom left):
   - Acts as the central hub for the admin, with options like viewing profiles, events, and managing images.

2. **Profiles List** (Middle left):
   - Displays a list of users or profiles, showing basic details such as user name and status.
   - Allows the admin to select specific profiles to view in more detail.

3. **Profiles Details** (Middle center):
   - Provides detailed information on a selected profile.
   - Options to edit the profile are present, allowing changes to fields such as names, roles, or participation status.

4. **Images** (Bottom center):
   - Allows the admin to manage event or profile images.
   - Displays a list of available image assets and options to upload or delete them.

5. **Entrant Profile** (Top right):
   - Displays an individual profile with the person’s name and role (such as an entrant to an event).
   - The “Update” button likely allows editing of the member’s details.

6. **Profiles QR Code** (Middle right):
   - Allows the admin to generate a QR code for profiles or events.
   - Provides options to share the QR code and a list of members registered to that event.

7. **Event Member Status** (Middle right):
   - Shows event details and members who have submitted a request for participation.
   - Lists users with statuses such as accepted or waitlisted.

8. **Elected Members List** (Top far right):
   - Displays a list of members who have been accepted to participate in the event.
   - Admin likely has the ability to manage or remove these members.

9. **Profile Info Form** (Middle far right):
   - Displays a form for editing user profile details such as name and contact information.
   - Can be used for updating individual member data by the admin.

10. **QR Code and User List** (Top middle-right):
   - Shows a generated QR code along with a list of users registered for the event. 
   - This screen enables viewing and managing the attendee list or accessing other event-related details.

11. **Detailed User List** (Bottom far right):
   - Provides detailed information on members attending the event.
   - Shows individual status updates like accepted, rejected, or waitlisted members.