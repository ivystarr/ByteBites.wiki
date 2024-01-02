# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a home page.
      * So that I can easily log out to keep my information secure.

## Restaurants

### Create Restaurants

* As a logged in user, I want to be able to create my own Restaurant.
  * When I'm on the `/restaurants/new` page:
    * I can enter in information for my restaurant, and hit a create button to submit
      * So I can start selling food!

### View Restaurants

* As a logged in or logged out user, I want to view offerings of restaurants
  * When I'm on the `/restaurants` page:
    * I can see a selection of all available restaurants
      * So I can browse potential places to eat from

* As a logged in user, I want to view the offerings of a specific restaurant
  * When I'm on the `/restaurants/:id` page:
    * I can view the description and all the items of a restaurant
      * So I can see more detailed information about a restaurant

### Updating Restaurants

* As a logged in user, I want to be able to edit my restaurant
  * When I'm on the `/restaurant/:id` page for any restaurant I own:
    * I can click on the "update" button to change the pictures, description, and name of my restaurant
      * So that I can keep everything about my business up to date

### Deleting Restaurants

* As a logged in user, I want to be able to edit my restaurant
  * When I'm on the `/restaurant/:id` page for any restaurant I own:
    * I can click on the "delete" button to remove my restaurant from ByteBites
      * So I can stop hosting my restaurant publicly

## Items

### Creating Items

* As a logged in user, I want to be able to add items to a restaurant I own
  * When I'm on the `/restaurant/:id` page for any restaurant I own:
    * I can click the "Add Item" button, and fill out relevant information.
      * So I can add a new Item to my restaurants offerings

### Viewing Items

* As a logged in or logged out user, I want to be able to view Items from a restaurant
  * When I'm on the `/restaurant/:id` page
    * I can see a neatly displayed list of all Items offered by the restaurant
      * So I can choose what I want to order from the restaurant

### Updating Items

* As a logged in user, I want to be able to update the items of a restaurant I own
  * When I'm on the `/restaurant/:id` page for any restaurant I own:
    * I can click the "Update Item" button next to any item, and fill out relevant information.
      * So I can change the information about the item I am offering

### Deleting Items

* As a logged in user, I want to be able to delete items from a restaurant I own
  * When I'm on the `/restaurant/:id` page for any restaurant I own:
    * I can click the "Delete Item" button next to any item
      * So I can change remove an item I am no longer offering
