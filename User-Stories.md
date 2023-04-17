# User Stories

## Users
On this platform, every user is considered an artist, and all features are conditionally rendered. To access full features, you must log in. However, you can still play songs on the browse page without logging in. To get started, navigate to the menu drop-down in the top-right corner, where you can:

- Sign up
- Log in

Use the demo user account
There are some basic validations for sign-up, but you can also demo this application and all its features by logging in with the demo user account in the login modal.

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

### Deleting Pins

* As a logged in user, I want to be able to delete my Boards by clicking a Delete button associated with the Board.
  * When I'm on the `/:username`, or `/:username/:boardTitle` pages:
    * I can click "Delete" to permanently delete a Board I have posted.
      * So that if I don't need/use that board anymore, I can remove it entirely.
