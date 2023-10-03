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
    * I can log out of my account and be redirected to a page displaying recent Posts.
      * So that I can easily log out to keep my information secure.

## Reviews

### Create Reviews

* As a logged in user, I want to be able to post new reviews.
  * When I'm on the `/new-review` page:
    * I can write and submit a new review with a star rating between 1 and 5.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent reviews.
  * When I'm on the `/reviews` page:
    * I can view the most recently posted reviews.

* As a logged in _or_ logged out user, I want to be able to view a specific review.
  * When I'm on the `/review/:id` page:
    * I can view the content of the reviews.


### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review anywhere that review appears.
  * When I'm on the `/review/:id` or `/users/:id/reviews` pages:
    * I can click "Edit" to make permanent changes to reviews I have posted.


### Deleting Reviews

* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review anywhere that review appears.
  * When I'm on the `/:itemId`, `/revies/:id`, or `/users/:id/reviews` pages:
    * I can click "Delete" to permanently delete a review I have posted.


## Shopping Cart

### Add Items into Shopping Cart

* As a logged in user, I want to be able to add items that I wish to purchase into my shopping cart:
  * When I am on the `/items` page:
    * I can click an add to shopping cart button to add that item to my shopping cart

### Viewing Shopping Cart

* As a logged in out user, I want to be able to view the items in my shopping cart.
  * When I am on the `/shopping-cart` page:
    * I can view all the items I have added to my shopping cart prior to checking out.

### Updating Shopping Cart

* As a logged in user, I want to be able to edit the quantity of the items that I wish to purchase:
  * When I am on the `/shopping-cart` page:
    * I can click the "+" or "-" icons to make changes to the quantity of the item I wish to change.

     
### Deleting Items in Shopping Cart 

* As a logged in user, I want to be able to delete items in my shopping cart by clicking the delete button/icon associated with item I wish to remove from my cart.
  * When I am on the `/shopping-cart` page:
    * I can click the delete button to permanently delete an item I have in my shopping cart.

