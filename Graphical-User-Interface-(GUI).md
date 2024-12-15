**Overview**

The GUI class is a JavaFX-based graphical user interface for a campus event management system. It allows users to log in with predefined roles and passwords, access role-specific functionalities, and perform relevant actions based on their account type (e.g., Administrator, Organizer, Student, or Teacher).

**Purpose**

This class is designed to:
1.Provide a login interface for users to enter their credentials.
2.Authenticate users based on a predefined username and password database.
3.Display personalized greetings and menu options based on the user’s role.
4.Navigate through role-specific actions in a user-friendly graphical environment.

**Features**

1.Login Functionality:
Users enter their username and password via text fields.
Authentication is performed against a predefined database.
Displays error messages for invalid credentials.

2.Role-Based Interface:
After a successful login, users are greeted with a role-specific message.
Each role (Admin, Organizer, Student, Teacher) has a tailored menu with unique options.

3.User Feedback:
Alerts and labels provide feedback for incorrect input or successful navigation.

**Extensions and Libraries Used**

JavaFX:
Provides the graphical components and scene management.
Key classes include Stage, Scene, VBox, Label, Button, TextField, and PasswordField.

Java Collections Framework:
Uses HashMap to store user credentials and role information.

**Structure**

* userDatabase and userRoles: Maps to store user credentials and corresponding role-specific greetings.
* start(Stage primaryStage): Entry point for JavaFX, initializes the primary login screen and sets up the application flow.
* authenticateUser(String username, String password): Validates the user’s credentials.
* openRoleScreen(Stage primaryStage, String username): Displays a role-specific greeting and navigation button.
* openMenu(Stage primaryStage, String role): Shows the role-specific menu options and allows the user to select actions.
* showInfo(String message): Displays an informational popup using JavaFX Alerts.

**User Flow**

1.Login:
Users are prompted to enter their username and password.
If the credentials are correct, they proceed to the role-specific greeting.
2.Role Selection:
Based on the username, the system identifies the user’s role.
Displays a greeting and a button to access role-specific actions.
3.Menu Navigation:
Users are presented with menu options specific to their roles (e.g., managing users for Admins or viewing events for Students).

**Scalability**

This class is designed to be extensible. Adding new roles or functionalities involves:
1.Updating the userDatabase and userRoles maps.
2.Adding logic to openMenu and other relevant methods to handle new roles or actions.

**Limitations**

* Hardcoded Credentials: The user credentials and roles are predefined in the code. For a production system, integration with a database or secure storage would be required.
* Limited Role Functionality: Each role currently has placeholder actions. Further development is needed to implement actual functionalities.

**Conclusion**

The GUI class provides a foundational structure for a campus event management system's graphical interface. It demonstrates role-based access control and user-specific interactions within a simple yet extensible design
