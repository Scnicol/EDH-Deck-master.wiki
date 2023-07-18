# MVP List for EDH-Deck-master _______________________
EDH-Deck-master is a website for users to create Elder Dragon Highlander (EDH) decks, review others decks they have created and challenge other players to games. They can also decide if they like the deck to order the cards online in a cart from different stores.

## 1. New account creation, log in, log out, and guest/demo login button

* loggedin Users 
     * can sign up, log in, and log out.
     * can create, update and delete their decks
     * can view anyones decks 
* loggedout Users
     * can view anyones decks

* Users can use a demo log in button to test the features of the website.

* When a user logs in they should be directed to the home page
     * the navigation bar should not show sign-up or log-in
     * the navigation bar should show your profile

* When a user logs out they should be directed to the homepage.
    * the navigation bar should not show logout
    * the navigation bar should show sign-up or log-in
    * the navigation bar should not show profile

# -----------------------------------------

Features:
## 1. Deck feature
Methods: GET, POST, PUT, DELETE

* Only logged in users are allowed to create, update or delete their decks
    * Create: Add individual cards to a deck through a search bar 
    * Delete: Remove individual cards from a deck
    * Update: change the name and description of a deck

* Anyone can view/read the deck from a list of everyones decks

## 2. Deck Wishlist feature
Methods: GET, POST, DELETE

* Only logged in users are allowed to create, view/read, or delete their Deck Wishlist
    * Create: Add a deck to their wishlist
    * Delete: Remove individual decks from the wishlist
    * Read: view their wishlist of decks

## 3. Review feature
Methods: GET, POST, DELETE

* Only logged in users are allowed to create and delete their own reviews
     * Create: Only logged in users are allowed to create their own reviews
     * Delete: Only logged in users are allowed to delete their own reviews

* Read: Anyone can view the reviews given to a specific deck in the decks details

## 4. Challenge feature

Methods: GET, POST, PUT, DELETE

* Only logged in users are allowed to view/read create update and delete their own challenges
     * Create: create a challenge against another user
     * Update: change the date, name and description of the challenge
     * Delete: cancel a challenge the user has made against another user

* Users may only challenge other users

Possible Bonuses:
Create a deck tester to actually test the functionality of the deck
add a "starting hand" button to randomly pick 7 cards out of the deck to test different starting hands.
For the challenge to use googlemaps to find a place they can play against each other.