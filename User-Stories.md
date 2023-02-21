# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.
      * So that I can easily log out to keep my information secure.


## Decks
/dashboard/:classId/decks
* As a logged in user I want to be able to create multiple decks per class
* As a logged in user I want to see all my decks in the main window
* As a logged in user I want to be edit my classes by clicking "edit" by the name of each deck
* As a logged in user I want to be able to delete classes by pressing "delete" by the name of each deck

## Cards
/dashboard/:classId/decks/:deckId
* As a logged in user I want to be able to create classes by cards on in the main window by the deck
* As a logged in user I want to see all my cards listed when a deck is selected and I begin to study
  * multiple decks can be studied at once
* As a logged in user I want to be edit my cards by selected "edit" when viewing all cards
* As a logged in user I want to be able to delete cards by pressing "delete" when viewing cards


## Classes
/dashboard and /dashboard/:classId
* As a logged in user I want to be able to create classes by clicking on the + sign in the navigation bar
* As a logged in user I want to see all my classes listed in the navigation bar
* As a logged in user I want to be edit my classes by clicking "edit" by the name of each class
* As a logged in user I want to be able to delete classes by pressing "delete" by the name of each class and in the navigation bar

## Mastery

* As a logged in user I want to be able to create my mastery after studying a card for the first time
* As a logged in user I want to see update my mastery after studying a card more than once

## Search

* As a logged in user I want to be able to search cards by keyword in the question or answer

## Dark Mode

* As a logged in user I want to be able to select dark mode to change the sites styling.

