## Users

### Sign Up

* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my credential and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
    * I would like to be redirected to a catered splash page that recommends me hiking trails in my area
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the`/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the main page.

***

## Trails

* As a user, I want to be able to view all the trails.
* As a user, I should be able to navigate the view all the details of a specific trail

***

## Bookmarks Lists

* As a logged in user, I would like to be able to bookmark a trail and sort it in my bookmarks list
* As a logged in user, I want to be able to view the bookmarked list's of the people I am following
* As a logged in user, I should be able to click on a button to create a bookmarks list, in this modal:
  * I want to be able to create Bookmarks List easily by a press of a button and giving the needed information.
  * I should be able to update bookmarks on a list easily as well by an update button.
    * I should also be able to delete a bookmark from a list or delete the list entirely with 2 separate buttons.
    * I should be prompted with a confirm delete button before deleting any bookmarks list

***

## Reviews

* As a user, I should be able to view the reviews for any hiking trail on the app
* As a logged in user, I want to be able to create a review for a trail I have visited
  * I want to be able to write a brief description about my experience as well as leave a rating
  * I should be able to edit or delete any review that I have given

***

## Follower/Following

* As a logged in user, I should be able follow any other user.
  * I should be able to view any bookmarks list that user has made public
  * I should be able to unfollow and previously followed user.

***

## Likes

* As a logged in user, I should be able to like any trail.
  * Those trails should be added to a unique 'Liked List' in my bookmarks list
  * I should be able to unlike and previously liked trail.