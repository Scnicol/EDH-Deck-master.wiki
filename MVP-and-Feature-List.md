# MVP List for EDH-Deck-master _______________________
EDH-Deck-master is a website for users to create Elder Dragon Highlander (EDH) decks, review others decks they have created and challenge other players to games. They can also decide if they like the deck to order the cards online in a cart from different stores.

## 1. New account creation, log in, log out, and guest/demo login button

* Users can sign up, log in, and log out.
* Users can use a demo log in button to test the features of the website.
* Users can't use certain features without logging in (almost all the features except viewing decks).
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
    * Add individual cards through a search bar 
    * Remove individual cards
    * a Deck is not finished unless it has a total of 100 cards
* Anyone can view/read the deck from a list of everyones decks

## 2. Cart feature

Methods: GET, POST, PUT, DELETE

* Only logged in users are allowed to create, update, view/read, or delete their cart
    * Add the whole deck to the cart
    * Add individual cards to the cart
    * Remove individual cards to the cart
    * Empty the cart 

## 3. Review feature

Methods: GET, POST, DELETE

* Only logged in users are allowed to create and delete their own reviews
* Anyone can view the reviews given to a specific deck in the decks details

## 4. Challenge feature

Methods: GET, POST, DELETE

* Only logged in users are allowed to view/read create and delete their own challenges
     * Users may only challenge other users

Possible Bonuses:
Create a deck tester to actually test the functionality of the deck
add a "starting hand" button to randomly pick 7 cards out of the deck to test different starting hands.
For the challenge to use googlemaps to find a place they can play against each other.