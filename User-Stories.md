# User Stories

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page:
    * I would like to be able to enter my email, username, and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Pins

### Create Pins

* As a logged in user, I want to be able to post new Pins.
  * When I'm on the `/new-pin` page:
    * I can create and upload a new Pin.
      * So that I can share my pins with other users.

### Viewing Pins

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Pins.
  * When I'm on the `/browse` page:
    * I can view the fifteen most recently posted Pins.
      * So that I can interact with any particular pin.

* As a logged in user, I want to be able to view a specific Pin and its associated Comments and Likes.
  * When I'm on the `/pins/:id` page:
    * I can view the content of the Pin, as well as the associated Comments and Likes.
      * So that I can read and add the Pin to a board as well as like/comment on it

### Updating Pins

* As a logged in user, I want to be able to edit my Pins by clicking an Edit button associated with the Pin anywhere that Pin appears.
  * When I'm on the `/:username` or `/:username/:pinTitle` pages:
    * I can click "Edit" to make permanent changes too Pins I have created.
      * So that I can fix any errors I make in my Pin.

### Deleting Pins

* As a logged in user, I want to be able to delete my Pins by clicking a Delete button associated with the Pin.
  * When I'm on the `/:username` or `/:username/:pinTitle` pages:
    * I can click "Delete" to permanently delete a Pin I have posted.
      * So that if I change my mind/want to delete a Pin, I have the ability to do so.

## Boards

### Create Boards

* As a logged in user, I want to be able to create a new Board.
  * When I'm on the `/:username` page:
    * I can create and add pins to a Board.
      * So that I can share my Board with other users.

### Viewing Boards

* As a logged in _or_ logged out user, I want to be able to view a selection of a user's Boards.
  * When I'm on the `/:username` page:
    * I can view all boards for a particular user.
      * So that I can interact with and view the board.

* As a logged in user, I want to be able to view a specific Board and its associated Pins, Comments, and Likes.
  * When I'm on the `/:username/:boardTitle` page:
    * I can view the content of the Board, as well as the associated Pins, Comments, and Likes.
      * So that I can read and add those pins to my own Board.

### Updating Boards

* As a logged in user, I want to be able to edit my Boards by clicking an Edit button associated with the Board on my profile page.
  * When I'm on the `/:username` or `/:username/:boardTitle` pages:
    * I can click "Edit" to make permanent changes to Boards I have created.
      * So that I can update/fix my boards to my liking.

### Deleting Boards

* As a logged in user, I want to be able to delete my Boards by clicking a Delete button associated with the Board.
  * When I'm on the `/:username`, or `/:username/:boardTitle` pages:
    * I can click "Delete" to permanently delete a Board I have posted.
      * So that if I don't need/use that board anymore, I can remove it entirely.
