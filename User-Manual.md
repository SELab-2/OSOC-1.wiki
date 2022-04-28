# Login Page

The login page is located at https://sel2-1.ugent.be/login. Currently we only support logging in with email, but we are planning on updating this to also support login with Github through OAuth2.

Before being able to log in, you need to make sure you have a valid account either by registering one yourself or using one that has been provided to you.

Once you are logged in, you will be rerouted to a waiting page if your account is disabled, otherwise you will be routed to a near-empty index page. On this index page you will see a header at the top with links to the various parts of the application, which are explained further in their own segments.

# Register Page

The register page is accessible through the link in the login page or by visiting https://sel2-1.ugent.be/register. Here you can create a new user by filling in the required form fields. Currently there is no feedback on why your form input can be incorrect (we will add this by the end of milestone 3 of course), so we'll put some information regarding this here:
- name: can not contain numbers or any special symbols except `,.'-`.
- email: should conform to the rules of any valid email.
- password: the only restriction is that the password should be between 8 and 64 figures long.

Once you have successfully created an account, you will be rerouted back to the login page where you can fill in those credentials and start using the application.

# Users Page

The users page is accessible by Admins and Coaches, however only Admins will be able to change the roles of users by changing the value of the select box in the right-most column of the table.

You can also search for users by name. To do this, click the magnifying glass next to the **Name** header and fill in the name of the user. This search is case-insensitive. To close this search bar, click on the magnifying glass again.

# Editions Page

The editions page is only accessible by admins and makes it possible to view previous editions. The current edition will be marked with an `active` flag and will always be the first edition listed. You can delete editions by clicking the red trashcan icon, currently there won't be an `are you sure?` confirmation button, so watch out!

You can create a new edition by pressing the `plus`-icon. This will open a form where you can input the name of this new edition. There is however no ability to update the current active edition, as this is something that has many consequences and we are not sure if we can trust all the admins with this kind of power. Follow the `Set an active edition` wiki post to do this.

When clicking the `Open Edition` button, you will be able to view different editions. This button updates the "currently looking at..." edition of the application. Route trough this edition by using the links in the header.

# Projects Page

The projects page consists of two parts. The projects list and the students list. An admin can create a new project by clicking the 'create new project' button top right. An admin can also edit or delete (delete action is currently broken) projects by clicking the edit icon next to the name of a project. This is also how you can change the assigned coaches and add, edit or remove positions. To create a position with a new skill, simply type in the skill name and press enter instead of selecting an existing skill.

To assign a student to a project, simply drag the student onto the project, a popup message will ask you to choose a position and give a reason for the assignment. To remove a student from a project, simply click the red X-mark next to the student, a popup will appear to ask you for confirmation.

You can search a project by name simply by typing into the search bar at the top and pressing enter or clicking the magnifying glass.

The sidebar with student results allows searching by name in the same way, as well as presenting the user with quite a few filter options. Simply changing one of the filter options will automatically apply the filter. Assigning or removing a student to or from a project will also update this list if the relevant filter is turned on.

# Students Page

This page is currently a WIP and only basic features are present.

To select a student, simply drag the student onto the main window from the left sidebar.
Once a student is selected, each coach can give a suggestion for this student including a motivation by using the controls at the top right.
An admin can use the extra controls to set a final status for each student.

The same sidebar as on the projects page is present here. It will also automatically update if you change the status of a student or add a suggestion to a student.


# Important Notes

- Refreshing or manually typing in the URL will redirect you to the login page, as the application currently does not persist the user information between sessions.
- The logout link currently does nothing, as there is no logout functionality or page added to this build of the application.