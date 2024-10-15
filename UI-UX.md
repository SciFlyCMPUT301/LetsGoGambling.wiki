<img width="1238" alt="Homescreen(Signup, user,organizer)" src="https://github.com/user-attachments/assets/eaf9c970-df79-460e-af05-972b2047684e">


This interface outlines the registration and login process for the app named **EVENTO**. Below is a breakdown of the flow:

1. **Home Screen**:
   - The main interface of the app with the logo of EVENTO. 
   - Two paths are indicated from the home screen:
     - **Device not recognized**: Leads to a first-time user sign-up screen.
     - **Device recognized**: Leads directly to the sign-in screen for returning users.(Device recognition is based on the device ID)

2. **Sign-Up (First-time user)**:
   - Users who are new to the app are directed to this screen. They can either log in or sign up. The options are presented via two buttons: **LOGIN** and **SIGN UP**.

3. **Create Account Type**:
   - If a user selects the "SIGN UP" option, they are asked to choose their account type: either **USER** or **ORGANIZER**.
   - This differentiates the app's functionality based on the role the user selects.

4. **Organizer (New User)**:
   - If the user selects "Organizer," they are taken to a sign-up form specific to event organizers. 
   - The form includes fields such as **Family Name**, **Email Address**, **Phone Number**, and **Family Address**.
   - After filling in these fields, the user can sign in.

5. **User (New User)**:
   - If the user selects "User," they are presented with a simpler sign-up form.
   - This form asks for basic information such as **Full Name**, **Email Address**, and **Phone Number**.
   - There's also a **Notification** toggle switch that seems to enable or disable notifications.

6. **Correctness of Fields**:
   - After submitting the form, the app verifies the correctness of the information.
   - If the entry is valid, the user proceeds to the next step.
   - If the entry is incorrect, they are prompted to re-enter their details.

7. **Sign-Up to Login**:
   - After successful sign-up, users are shown a screen thanking them for signing up and instructing them to log in to continue.

8. **Sign In (Returning User)**:
   - If the device is recognized or if the user reaches this screen after sign-up, they can sign in.
   - The form includes fields for **Email Address** and **Password**, along with options for **Remember Me** and **Forgot Password**.
   - If login is successful, the user is directed to the app’s main content.