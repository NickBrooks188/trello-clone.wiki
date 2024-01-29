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

**Get boards**
* As a logged in user, I want to be able to view any boards which I have access to in my home page.
* When I'm on the `/home` page:
    * I can click on any board to view that board's page with lists and cards.

**Put boards**
* As a logged in user, I want to be able to edit any boards which I own in my home page.
* When I'm on the `/home` page:
    * I can click on an edit button next to any board I own which will open an edit board popup.
        * Within this popup, I can edit a board's name, description or theme.

**Delete boards**
* As a logged in user, I want to be able to delete any boards which I own in my home page.
* When I'm on the `/home` page:
    * I can click on an delete button next to any board I own which will open a confirm delete board popup.
        * Within this popup, I can choose to confirm board deletion or cancel board deletion so I am unlikely to accidentally delete a board.

**Post boards**
* As a logged in user, I want to be able to create boards from my home page.
* When I'm on the `/home` page:
    * I can click on an `+ create new board` button which will open a create board popup.
        * Within this popup, I can choose the new board's name, description and theme.
        * Upon creation, the new board will appear in my list of boards that I have access to

**Get Lists**
* As a logged in user, on the board page, I want to be able to view all lists associated with that board.
* When I'm on the `/boards/:boardId` page:
    * I can view all lists (with names) associated with the board, in order (from left to right).

**Put Lists**
* As a logged in user, on the board page, I want to be able to edit all lists associated with that board.
* When I'm on the `/boards/:boardId` page:
    * I can click on the list's name to be able to edit the list name.
    * I can drag around lists to change their order in the board.

**Delete Lists**
* As a logged in user, on the board page, I want to be able to delete any lists associated with that board.
* When I'm on the `/boards/:boardId` page:
    * I can click on the `...` next to the list's name open a list popup:
    * I can click a button on this popup to delete a list.
    * After deletion, the list no longer appears on the board page.

**Post Lists**
* As a logged in user, on the board page, I want to be able to create a lists associated with that board.
* When I'm on the `/boards/:boardId` page:
    * I can click `+ create new list` button which will place a new list down which I can name.
    * If I click away without creating a name for the list, the list is not created and disappears from the board.
    * After adding the list, it appears in the board.

**Get Cards**
* As a logged in user, on the board page, I want to be able to view all cards associated with all lists.
* When I'm on the `/boards/:boardId` page:
    * I can view all cards (with names, images, labels and an icon indicating the presence of a description) in order from top to bottom on a list.
    * I can click on a card to open a popup with more details for the card, including the description and assignments.

**Put Cards**
* As a logged in user, on the board page, I want to be able to edit all cards associated with that board.
* When I'm on the `/boards/:boardId` page:
    * I can click on the card to open a popup from which I can edit the card's various attributes.
    * I can drag around cards to change their order in the list or move them between lists.

**Delete Cards**
* As a logged in user, on the board page, I want to be able to delete any cards associated with that board.
* When I'm on the `/boards/:boardId` page:
    * I can click on the card to open a popup from which I can see a "delete card" button.
    * After deletion, the card no longer appears in the board.

**Post Cards**
* As a logged in user, on the board page, I want to be able to create a card associated with an existing list.
* When I'm on the `/boards/:boardId` page:
    * I can click `+ create new card` button which appears at the bottom of each list.
    * If I click away without creating a name for the card, the card is not created.
    * After adding the card, it appears in the list with the given name and no additional attributes.