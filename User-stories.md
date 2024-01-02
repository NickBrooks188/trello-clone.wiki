**Sign up**

* I want to be able to sign up for the website via a sign-up form.
* When I'm on the `/signup` page:
    * I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
* When I enter invalid data on the sign-up form:
    *  I would like the website to inform me of the validations I failed to pass, before hitting submit.
    * So that I can try again without needing to refill forms I entered valid data into.


**Log in**

As a registered user, I want to be able to log in to the website via a log-in form.
* When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a form.
    * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my email but not password.


**Demo User**
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

**Log Out**
* As a logged in user, I want to log out via an easy to find log out button that pops out under the profile button.
* While on any page of the site:
   * I can log out of my account and be redirected to a long/signup page.

Get boards
* As a logged in user, I want to be able to view any boards which I have access to in my home page.
* When I'm on the `/home` page:
    * I can click on any board to view that board's page with lists and cards

Put boards
* As a logged in user, I want to be able to edit any boards which I own in my home page.
* When I'm on the `/home` page:
    * I can click on an edit button next to any board I own which will open an edit board popup
        * Within this popup, I can edit a board's name, description or theme

Create boards
* As a logged in user, I want to be able to delete any boards which I own in my home page.
* When I'm on the `/home` page:
    * I can click on an delete button next to any board I own which will open a confirm delete board popup
        * Within this popup, I can choose to confirm board deletion or cancel board deletion so I am unlikely to accidentally delete a board
