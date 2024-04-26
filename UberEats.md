# Group1 UberEats Clone

## Database Schema
![Untitled (7)](https://github.com/ASharfi13/Group-UberEats-Clone/assets/141050946/47d3694c-b313-408a-a365-318e22059a49)
## User Stories

## Users

### Unauthorized & Not Logged In User Permission

* As an unauthorized and unregistered user, I should have access to the website’s `"/"` home page:
    * When on the Home Page:
        * I can navigate across different restaurants
        * I can click on a Restaurant and be redirected to the its Details page at `“/restaurants/:restaurant_id"`.
            * On the Restaurant Details page, I can select Menu Items and add them to the cart, while logged out and unauthorized
        * Clicking the ‘Check-Out’ button on the Shopping Cart Modal, while logged out & unauthorized, will trigger the sign-in modal to appear.

### Log-In / Sign-Up
* As an unauthorized and unregistered user, and I click on the three-bars icon on the top-left of the screen, a side modal will appear with the sign-up and sign-in buttons.
    * If I am an existing user, I can click on the sign-in button and a modal will appear where I will enter my credentials and upon successful validation, be redirected to whatever page I was on.
    * If I am not an existing user, I can click on the sign-up button and a modal will appear where I can enter my credentials and make a new account. 
* As an unauthorized and unregistered user, after clicking the ‘Sign-Up’ button, I should have access to the sign-up form.
    * I should be able to enter my full name, email address, password, address
    * After successfully entering my information, I should be redirected to whatever page I was currently on.
    * If I click on the three-bars icon a side modal will appear and I should be able to see my name and email information next to a profile icon as well as navlinks that allow me to view my past orders (My Orders), past reviews I've written (My Reviews), add funds to my wallet (Add Funds), and create a new restaurant (Add Restaurant). 

### Shopping-Cart
* Either a logged-in or unauthorized user can add Menu Items to the shopping cart from the Restaurant details page.
    * On the Restaurant Details page, I can click on a button that says "Add To Cart" in the menu item card, and the cart modal will slide from the right and show me the current items in my cart. 
    * I should be able to access my cart on any page in the Nav Bar.
    * Clicking on my cart will allow me to see a summarized list of all the menu items in the cart. On the restaurant details page, after adding a menu item to my cart, a button titled "Remove Item From Cart" will appear. Clicking on it will allow me to remove the menu item from the cart.
    * If I attempt to add Menu Items from a different Restaurant to my cart, a warning modal will pop up and inform me that if I want to create a new cart I will need to checkout or clear the current cart. 

### Check-out (logged-in only)
* As a logged-in user at cart modal, I should be able to see how much money I have in my wallet, the menu items (details of each menu item and price) I have in my cart, the total price at the bottom, and a "Check Out" button.
    * If I have enough funds in my wallet, I can click the 'Check-Out' button and be re-directed to the 'Past-Orders' page where I can see the details of my latest order.
    * If not and I attempt to click the "Check Out" button, a modal will appear letting me know I have insufficient funds. I can add funds to my wallet by clicking on the ‘Add Funds’ button in the profile drop-down menu. Clicking on the ‘Add Funds’ button will trigger the "Add Funds" modal at where I can add more money to my wallet.
    * After successfully checking out, it should take me to the past orders page at `“/orders”` where I will be able to see my latest order and its details.

### Creating A New Restaurant (logged-in only)
* As a logged-in user, if I am on the home page and I click on the three-bars icon, I should see  a button that says “Add Restaurant”.
    * After clicking the button, I should be redirected to a new form page at `“/restaurants/new”` where I can enter the following information for my new restaurant:
        * I should be able to provide a name, location, type, one image file.
    * After successfully submitting the form, I should be relocated to my new Restaurant Details page at `“/restaurants/:restaurant_id"`.

### Restaurant Details
* On the Landing Page page, if I am the owner of the Restaurant I should be able to see an edit button called “Edit Restaurant” underneath my Restaurant Card.
* If I click on my Restaurant Card, I should be re-directed to my Restaurant's details page where I can see the ‘Edit’ and 'Delete 'buttons on all of the menu-items. At the bottom of Restaurant details page, I should also see a button called "Edit Restaurant" where if I click on it, I should be redirected to the edit Restaurant form page at `“restaurants/restaurant_id/edit”` where all of the previously filled information will be present in the inputs for each form component.
* At the bottom of the Restaurant Details page, I should also see a red button called ‘Delete Restaurant’. If I click on the ‘Delete’ button, a modal should appear that should ask me if I’m sure I want to delete the Restaurant. There should be two options in the modal, “Yes” or “No”.
* If I click “Yes”, the modal should disappear and I should be redirected to the home page at `"/"` where the restaurant will no longer exist review. If I click “No”, the modal should disappear and the review should remain there.

### Creating A New Menu Item (logged-in and owner only)
* As a logged-in user, if I am the owner of a restaurant and I am on the restaurant details page, I should be able to see a button called "Add Menu Item" at the bottom of the page. If I click on this button, I should be redirected to the new Menu Items form page at `“menu-items/new”` where I can input the following to create a new Menu Item.
    * I should be able to provide a name, type, price, and a single image file
    * After successfully submitting the form for a new Menu Item, I should be redirected to the Restaurant Details page at `“restaurants/restaurant_id”` where my new Menu Item will be present.

### Menu Item Details
* On the Restaurant Details page, if I am the owner of the Restaurant I should be able to see an edit button called “Edit” and a delete button called “Delete” on all of the Menu Items.
* If I click on the ‘Edit’ button, I should be redirected to the new Menu-Items form page at `“menu-items/menu-item_id/edit”` where all of the previously filled information will be present in the inputs for each form component.
* If I click on the ‘Delete’ button, a modal should appear that asks me if I’m sure I want to delete the Menu Item. There should be two options in the modal, “Yes” or “No”.
* If I click “Yes”, the modal should disappear and after the page refreshes, the review I deleted should be gone.
* Navigating to the Restaurant Details page at `“restaurants/restaurant_id”` should also not display the Menu Item.
* If I click “No”, the modal should disappear and the Menu Item should remain there.

### Reviews
* If I am not logged in and an unauthorized user or logged in, If I am at the Restaurant Details page I should be able to see a section containing all of the reviews for that Restaurant.
* Each Review should contain a star rating, the name of the person who left the review, and the actual review content.
* If I am logged in and navigate to the Orders page at `“/orders”`, I should see a navlink called "Add A Review" on only the latest order. 
* After clicking on the navlink, I should be redirected to the Review form page at `“/reviews/new”` where I should be able to put the following information.
    * I should be able to click on anywhere from 1 to 5 stars when leaving a star rating and enter a description of what I liked or disliked in a text box.
    * After successfully filling out the description and providing a star rating, I should be able to click a ‘Submit’ button and be redirected to the respective Restaurant Details page at `“restaurants/restaurant_id”` where I can see my new review.
* If I navigate back to the My Reviews page at `"/orders/reviews"`, I should be able to see all of my reviews and in each review card, I should see a button called ‘Delete”.
* If I click on the ‘Delete’ button, a modal should appear that should ask me if I’m sure I want to delete the review. There should be two options in the modal, “Yes” or “No”.
* If I click “Yes”, the modal should disappear and after the page refreshes, the review I deleted should be gone.
* Navigating to the Restaurant Details page at `“restaurants/restaurant_id”` should also not display the review.
* If I click “No”, the modal should disappear and the review should remain there.

# Features List 
## Users: 
* User should be able to create an account. 
* User should be able to log in with an existing account. 
* User should be able to access a wallet and add funds to their wallets. 


## Restaurants: 
* User should be able to create a Restaurant.
* User should be able to delete a Restaurant.
* User should be able to update a Restaurant. 
* User should be able to delete a Restaurant. 

## Menu Items: 
* User should be able to create a Menu Item.
* User should be able to delete a Menu Item.
* User should be able to update a Menu Item. 
* User should be able to delete a Menu Item. 

## Shoppping Cart: 
* User should be able to add Menu Items to their cart. 
* User should be able to remove Menu Items from their cart. 
* User should be able to checkout and view a history of their latest order. 

## Reviews: 
* User should be able to create a Review. 
* User should be able to delete a Review. 
* User should be able to see their Reviews on the Restaurant Details page. 
