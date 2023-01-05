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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on profile button to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on sign up and login modals:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

### Create Primary and Secondary Reviews

* As a logged in user, I want to be able to create a primary review for a dish:
  * When I'm on the `/` page:
    * I can use the create a dish filter modal.
    * If a primary review exists for a dish, a secondary review will be created and added to the primary review page
      *The user will be redirected to the primary review page that has the secondary review 
    * If the name field is unique a new Primary Review can be created for that specific dish 
      *The user will be redirected to the new Primary Review page



### Viewing Primary and Secondary reviews

* If a search matches the user will redirect to '/dish/:dishid' to display the reviews page
  * When I'm on the `/dish page:
    * I can view the primary dish and associated secondary reviews
* The slider on the main page can redirect the user to several primary dish pages.


### Updating Primary and Secondary Reviews

* As a logged in user, I want to be able to edit my primary and secondary reviews by clicking an Edit button associated with the review anywhere that it appears.
  * The user can edit the description, rating, and category fields

### Deleting Primary and Secondary Reviews

* As a logged in user, I can delete my primary review if there is no associated secondary reviews.
* As a logged in user I can delete the secondary reviews that I created.