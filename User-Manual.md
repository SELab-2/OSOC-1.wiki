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

# Students Page

This page is highly WIP and does not work correctly.

# Important Notes

- Refreshing or manually typing in the URL will redirect you to the login page, as the application currently does not persist the user information between sessions.
- The logout link currently does nothing, as there is no logout functionality or page added to this build of the application.