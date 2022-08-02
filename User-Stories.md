## Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * There should be a styled form allowing me to input my email, name, username, and password.
        * The website should log me in upon successful registration.
    * When I enter invalid data on the sign-up form:
        * The website should inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try resubmit valid inputs conveniently.

Acceptance Criteria:
* Upon clicking the `Sign Up` button, the user should be redirected to the sign up page.
    * The sign-up form should only appear and be accessible to users not currently logged in.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a `Log in` Navlink under the form that redirects the user to the Log in page.
* The website should log the user in after successfully submitting a sign up form, and redirect them to their personal feed.

## Cars
### Post Cars
* As a registered user, I want to be able to post a car for booking:
    * Will have to enter name, full address, description, and price per day
    * Will have to click a button that leads to the form to complete creating car

Acceptance Criteria:
* Upon posting the information the user should be directed to the specific car post
* If the form is submitted with invalid data, the form should re-render with error messages
* User who are not logged in will not have access to the form to create cars

### Edit Cars
* As a registered user, you can edit the cars details:
    * You can re-enter the details in the same create post cars form
    * Will have to click a button that leads to the form that edits the car

Acceptance Criteria:
* Upon editing the information the user should be redirected to the specific car post
* If the form is submitted with invalid data, the form should re-render with error messages
* User who are not logged in will not have access to the form to edit cars
* Can only edit car if the user created the car

### Delete Cars
* As a registered user, you can delete a car post:
    * Deleting a car post will remove it from the site
    * Button to delete the car post
    * Deleting a car post will cascade delete the bookings associated

Acceptance Criteria:
* Upon deleting the information the user should be redirected to the home page
* User who are not logged in will not have access to the form to delete cars
* Can only delete car if the user created the car

### Read Cars
* Home page will display all the cars on the site
* Logged in or not logged in users will be able to see the cars posts

Acceptance Criteria
* Gallery of car posts will display on the home page
* User profile page will display the names of the cars owned by user
* Regardless of logged in status you can visit individual car posts


## Bookings
### Create Bookings
* As a logged in user I can create bookings on a specific car

Acceptance Criteria:
* Calendar that will allow to select dates with a button that will allow to submit the booking
* Users will not be able to book already booked cars

## Read Bookings
* Calendar will display which dates are taken already with bookings
* User profile will also list all bookings associated with the user

Acceptance Criteria:
* User will not be able to book dates that are shown as already booked
* Will be able to view bookings on user profile page

### Edit Bookings
* As a logged in user you can edit booking dates for specific car bookings

Acceptance Criteria:
* There's an edit button that will allow to edit the bookings
* You can only edit bookings that the user itself created
* Will not be able to edit bookings over dates that have already been taken

### Deleting Bookings
* As a logged in user you can delete booking dates for specific car bookings

Acceptance Criteria:
* There will be a delete button that will allow users to delete bookings
* Deleted bookings will free up calendar time
* Deleted bookings will no longer show up on user profile




