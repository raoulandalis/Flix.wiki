## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, first name, last name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on /login page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

# Posts

### Create Posts
* As a logged in user, I want to be able to make a new post.
  * When I'm on the /posts and /users/:id pages:
    * I can write and submit a new post.
      * So that I can share my thoughts, films and critiques with my friends.

### Viewing Posts
* As a logged in user, I want to be able to view a selection of the most recent posts with their associated reviews.
  * When I'm on the /posts page:
    * I can view the ten most recent posts.
      * So that I can read and interact with the thoughts and reviews of my friends.
* As a logged in user, I want to be able to view a specific post and its reviews.
  * When I'm on the /posts page:
    * I can view the full content of the post, as well as the associated reviews after clicked on a post.
      * So that I can read and interact with the thoughts and reviews of my friends, and add my own thoughts and reviews to the post.

### Updating Posts
* As a logged in user, I want to be able to edit my posts by clicking a menu button that displays an edit option on the associated post anywhere that post appears.
  * When I'm on the /posts, or /users/:id/posts pages:
    * I can click "Edit" to make permanent changes to posts I've made.
      * So that I can fix any errors I make in my posts.

### Deleting Posts
* As a logged in user, I want to be able to delete my posts by clicking a menu button that displays a delete option on the associated post anywhere that post appears.
  * When I'm on the /posts, or /users/:id/posts pages:
    * I can click "Delete" to permanently delete a post I've made.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.


# Reviews

### Create Review
* As a logged in user, I want to be able to make a new review by clicking 'Add review'.
  * When I'm on the /users/:id/reviews page:
    * I can write and submit a new review.
      * So that I can share my thoughts I'd like to share to any user on the platform.

### Viewing Reviews
* As a logged in user, I want to be able to view a specific post's details.
  * When I'm on the /post/:id, /users/:id/review or /reviews page:
    * I can view the full details of the post by clicking the post.
      * So that I can see the details/reviews of the post.

### Updating Reviews
* As a logged in user, I want to be able to edit my reviews by clicking a menu button that displays an edit option on the associated post anywhere that review appears.
  * When I'm on the /post/:id, or /users/:id/reviews pages:
    * I can click "Edit" to make permanent changes to reviews I've made.
      * So that I can fix any errors I make in my review details.

### Deleting Reviews
* As a logged in user, I want to be able to delete my reviews by clicking a menu button that displays a delete option on the associated product anywhere that review appears.
  * When I'm on the /post/:id, or /users/:id/reviews pages:
    * I can click "Delete" to permanently delete a review I've made.
      * So that when I realize I shouldn't have made this review, I can easily remove it.


# Friends

### Viewing Friends
* As a logged-in user, I want to be able to view my list of friends.
  * When I'm on my /users/:id page:
    * I can see a list of my friends' usernames or profile pictures.
      * So that I can quickly access and navigate to their profiles.

### Adding Friends
* As a logged-in user, I want to be able to add friends to my friends list.
  * When I'm on the /users/:id page or viewing a user's profile:
    * I can click on an "Add Friend" button to add that user to my friends list.
      * So that I can connect and interact with other users/user's posts on the platform.

### Deleting Friends
* As a logged-in user, I want to be able to remove friends from my network.
  * When I'm on my friends /users/:id page:
    * I can click on a "Remove Friend" button next to a friend's name or profile.
      * So that I can remove friends that I don't want to be connected with.


# Watchlist/Queue

### Viewing Watchlist/Queue
* As a logged-in user, I want to be able to view my watchlist/queue my profile page.
  * When I'm on a /users/:id page,
    * I can see a list of movies queued to be watched, including the movie's name and image.
      * So that I can read and engage with the watchlist. 

### Adding Movies
* As a logged-in user, I want to be able to add movies to the watchlist/queue.
  * When I'm on /users/:id page,
    * I can find a movie in the database using a dropdown and click a "Add Movie" button to submit my movie.
      * So that I can share which movies I have queued to watch.

### Deleting Movies
* As a logged-in user, I want to be able to delete my own movies in the watchlist/queue.
  * When I'm viewing /users/:id/ page and I have previously added a movie:
    * I can click on a "Delete" button next to the movie to remove it.
      * So that I can remove a movie if I change my mind or decide not to watch it.

# Playlist

### Viewing Playlists
* As a logged-in user, I want to be able to view my playlist my profile page.
  * When I'm on a /users/:id page,
    * I can see a customized list of movies categorized by user preference, including the movie's name and image.
      * So that I can read and engage with the playlist. 

### Creating Playlists
* As a logged-in user, I want to be able to create a playlist that is named based on user preference.
  * When I'm on /users/:id/create page,
    * I can create a customized list of movies i.e. "Do not watch", "Must See", "Rom-Coms"
      * So that I can share which playlists are good for certain situations.

### Deleting Playlists
* As a logged-in user, I want to be able to delete my own playlists.
  * When I'm viewing /users/:id/ page and I have previously added a playlist:
    * I can click on a "Delete" button next to the playlist to remove it.
      * So that I can remove a playlist if I change my mind or decide I don't like it.