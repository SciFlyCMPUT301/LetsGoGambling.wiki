<img width="917" alt="Screenshot 2024-11-08 at 12 30 13 PM" src="https://github.com/user-attachments/assets/7c191000-25a1-4b3c-af96-fa31dd26bc20">


**NEW USER**
<img width="590" alt="Screenshot 2024-11-08 at 12 27 54 PM" src="https://github.com/user-attachments/assets/db025588-4955-4e04-943e-bace7b48cc34">

1. **New Device**: Welcomes new users and prompts profile creation if the device ID is unrecognized.
2. **Profile Creation**: Users can add a profile picture and enter personal information (name, email, optional phone number).
3. **Home Page**: Allows navigation to Event Creation, Events, Notifications, and Profile sections.
4. **Profile Editing**: Users can view and edit profile details, including notification settings.
5. **Options**: Users can save, delete, or cancel changes in the profile editing view.
<img width="388" alt="Screenshot 2024-11-08 at 12 32 47 PM" src="https://github.com/user-attachments/assets/defb24c6-c1d5-441e-a6a6-a147284abe82">


<img width="170" alt="Screenshot 2024-11-08 at 12 33 01 PM" src="https://github.com/user-attachments/assets/45c7c1df-6da7-4304-85a1-f6304e2c7ef9">

1. **Home Page**: Contains buttons to navigate to key sections: Event Creation, Events, Notifications, and Profile. Each button leads to a corresponding page.

2. **Event Creation Page**: Allows users to create a new event by entering details like description, image URL, location, max participants, and waiting list limit. A "Create Event" button submits the event.

3. **Events Page**: Displays a list of events, each with a brief description. There’s an "Add" button at the bottom, likely for adding new events or performing another action related to events.

4. **Notifications Page**: Shows notifications for the user. If no notifications are available, a message is displayed with an option to go back to the home page.

5. **User Profile Page**: Similar to the profile creation view, this page lets users view and edit their profile, upload or remove a photo, and edit information like name, email, and phone.


**ORGANIZER VIEW**

<img width="492" alt="Screenshot 2024-11-08 at 12 42 51 PM" src="https://github.com/user-attachments/assets/8aa6a62a-6e23-4d7f-83ca-257c1c40e531">
<img width="518" alt="Screenshot 2024-11-08 at 12 46 56 PM" src="https://github.com/user-attachments/assets/727c5aa1-a776-4cec-86f6-e518fa31b5f2">

The storyboard illustrates the organizer's view of an Event Lottery System application, showing different functionalities accessible from the main organizer screen. Here’s a breakdown:

1. **Event List**: The organizer starts by selecting an event from a list of available events (e.g., "Event Title 9") to manage various participant lists and actions for that event.

2. **Organizer View Menu**: Upon selecting an event, the organizer can access options such as:
   - **View Waiting List**: Displays participants waiting to join the event.
   - **Draw Winners**: Randomly selects participants from the waiting list and displays them in a "Winners List."
   - **View Selected Participants**: Shows a list of participants who have been selected for the event.
   - **View Canceled Participants**: Lists participants who were canceled or withdrew from the event.
   - **View Signed-Up Participants**: Displays participants who successfully signed up.
   - **Draw Replacement**: Allows the organizer to select replacements if winners decline.
   - **Show QR Code**: Likely provides a QR code for event check-ins or information.

3. **Navigation**: Each screen has a “Back to Home” or similar button for easy navigation back to the main organizer screen or event list.

The screens are connected with arrows indicating navigation paths and functionality flows, such as viewing, replacing, and managing participants within the app.

**Existing User Flow:**

![SciFly](https://github.com/user-attachments/assets/c9ac64e8-1f98-4864-bfbb-d404bee13a07)

1. **Welcome Screen (Existing User)**:
   - This screen is a welcome page for returning users, displaying a greeting with the username or ID (e.g., “Welcome back, {deviceID}”).
   - After this screen, users are directed to the **Home Page**, setting the initial tone with a personal touch.

2. **Home Page**:
   - The main navigation hub, allowing users to access four main features: **Create Event**, **Events**, **Notifications**, and **Profile**.
   - Each button links to a specific screen, creating a straightforward and efficient flow for users to navigate the app.

3. **Create Event (Event Creation Form)**:
   - This screen lets users create a new event by entering details such as:
     - Event Name
     - Location
     - Participant Limit
     - Ticket Price
   - The “Create Event” button at the bottom saves the information and likely adds the event to the **Events** list, visible to all users.

4. **Events (Event List)**:
   - This screen shows a list of available events, each with an icon and brief details like event name and description.
   - Users can scroll through this list to browse events. Tapping on an event redirects to a more detailed event page (not shown in the prototype).
   - An **Add** button at the bottom allows users to add a new event, providing a shortcut to the **Create Event** screen.

5. **Event Creation Page (Confirmation/Editing)**:
   - After filling out the event creation form, users are directed here to confirm the information.
   - Users can make further edits if needed before finalizing the event.

6. **Notifications**:
   - This screen displays any notifications relevant to the user, such as updates or reminders related to events.
   - If there are no notifications, users see a message like “No notifications,” with an option to enable notifications if disabled.

7. **Profile Page**:
   - This screen allows users to view and edit their profile information, including:
     - Username
     - Email address
     - Phone number
     - Gender
   - Users can tap **Edit Profile** to make changes and **Save** to update their profile details.

### Flow Details:

1. **Starting Point**:
   - Users who return to the app see the **Welcome Screen**, after which they’re taken to the **Home Page**.

2. **Navigation**:
   - From the **Home Page**, users can access any major feature:
     - **Create Event**: Opens the event creation form.
     - **Events**: Shows the list of current events.
     - **Notifications**: Shows any new alerts or updates.
     - **Profile**: Opens the user profile for viewing or editing personal details.

3. **Event Creation Flow**:
   - Users tap **Create Event** from the **Home Page** or the **Add** button on the **Events** screen.
   - They’re taken to the **Create Event** form to enter event details.
   - After filling out the form, users can confirm and edit information on the **Event Creation Page**.
   - Once confirmed, the event gets added to the **Events** list.

4. **Browsing Events**:
   - Users navigate to the **Events** screen to browse and select events.
   - Each event can be clicked for more details (not shown here).
   
5. **Notification Flow**:
   - Users check **Notifications** to stay updated with reminders or event-related alerts.
   - If notifications are disabled, there’s an option to turn them on.

6. **Profile Management**:
   - Users navigate to **Profile** from the **Home Page**.
   - Here, they can view and update their profile information. Changes are saved by tapping **Save** after editing.

**Admin View Flow:**

![SciFly](https://github.com/user-attachments/assets/eb0bdf73-7963-4bfb-aa09-a23eee32727d)

1. **Admin Profile Screen**:
   - This is the main dashboard for administrators, displaying the username at the top.
   - From here, admins can access four main sections:
     - **Events**: Manage all events in the system.
     - **Users**: Access and manage user information.
     - **Facilities**: Oversee facility details.
     - **Images**: Manage image assets related to events or users.

2. **Event List**:
   - Displays a list of events, each represented by an item (e.g., “Item 1,” “Item 2”).
   - At the bottom, there are two buttons:
     - **Admin Page**: A shortcut to return to the **Admin Profile** screen.
     - **Add**: Opens a screen for adding new events to the list.

3. **User List**:
   - Lists all users in the system, with each user represented by an item.
   - Similar to the **Event List** screen, there are two buttons:
     - **Admin Page**: Redirects back to the **Admin Profile**.
     - **Add**: Allows the admin to add new users to the system.

4. **Facility List**:
   - Shows a list of facilities available for events or other purposes.
   - Contains two buttons at the bottom:
     - **Admin Page**: Links back to the **Admin Profile** screen.
     - **Add**: Opens a screen for adding new facilities.

5. **Image List**:
   - This screen displays a list of image items, which could be media assets associated with events or users.
   - Like the other list screens, there are two bottom buttons:
     - **Admin Page**: A shortcut to navigate back to the **Admin Profile**.
     - **Add**: Allows for adding new images to the list.

### Flow Details:

1. **Starting Point**:
   - The admin begins at the **Admin Profile Screen**, where they can choose to manage events, users, facilities, or images.

2. **Navigation from Admin Profile**:
   - Selecting a category (e.g., **Events**) takes the admin to the respective list (e.g., **Event List**).
   - Each list screen allows the admin to:
     - View and manage items within that category.
     - Use the **Admin Page** button to quickly return to the **Admin Profile Screen**.
     - Add new items to the list by tapping the **Add** button.

3. **Adding New Items**:
   - Each list screen provides an **Add** button, which presumably opens a form to input details for a new item (e.g., new event, new user, etc.).

4. **Returning to Admin Profile**:
   - The **Admin Page** button at the bottom of each list screen serves as a shortcut to return to the **Admin Profile Screen**, making navigation efficient and intuitive.

This admin dashboard offers a centralized and organized way for administrators to manage events, users, facilities, and images, with clear navigation and easy access to adding new items or returning to the main admin hub.
