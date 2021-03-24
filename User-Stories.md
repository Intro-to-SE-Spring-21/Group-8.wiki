# Core Feature 1: Tweeting  

## User Story 1: Create tweet  

As a user I want to be able to create a tweet and send it out across the network.

**Priority:** High  

**Risk:** High  

**Story Points:** 5 

### Sub Stories 

As a user I want to be able to select the create tweet button. <br/>
As a user I want to be able to write into the text box.  <br/>
As a user I want to be hit the ‘Submit tweet’ button and be redirected to my profile feed where my new tweet will be presented.  <br/> 

### Task Breakdown:

[Work in progress]

* Create Database to store post information  <br/>
* Create Form to have information inputted  <br/>
* Create a submit button when information is ready to post  <br/>

### Acceptance Criteria: 

[Work in progress]

* A User who has completed a post return them to Live Scroll  <br/>
* A User who hits the cancel button return them to Live Scroll  <br/>


## User Story 2: “Retweet"  

As a user I want to be able to retreat another user's tweet so that it appears on my account feed and my followers can see it.

**Priority:** Low  

**Risk:** Medium  

**Story Points** 3 

### Sub Stories 

As a user I want to be able to view the desired tweet to repost  <br/>
As a user I want to be able to select the retweet button under another user’s post.  <br/>
As I user I want to be able to view the new retweeted tweet under my profile.  <br/>

### Task Breakdown:  

 [Work in progress]

* Create "retweet" button to make pointer to past post  <br/>
* Create Database to store past information  <br/>
* Create Form to Add extra information to "retweet"  <br/>
* Create submit button when information is ready to post  <br/>

### Acceptance Criteria:  

[Work in progress]  

* A User who has completed a post return them to Live Scroll  <br/>
* A User who hits the cancel button return them to Live Scroll  <br/>


## User Story 3: Deleting a tweet  

As a user I want to be able to delete my own previous tweet.  

**Priority:** Low  

**Risk:** High  

### Sub Stories 
As a user I want to be able to navigate to my profile and view my previous tweets  <br/>
As a user I want to be able to select the ‘delete tweet’ button under the desired tweet.  <br/>
As a user I want to be prompted asking if I am sure I want to delete the tweet.  <br/>
As a user I want the tweet to be removed from my account.   <br/>

### Task Breakdown:  

[Work in progress]

* Create delete button on personal post  <br/>
* Create form for confirmation  <br/>
* Delete tweet from database  <br/>

### Acceptance Criteria:  

[Work in progress]

* A User who has completed deleting tweet return them to Account Page <br/>
* A User who hits cancel button return them to Account Page <br/>


# Core Feature 2: "Like"  

## User Story 4: Liking another tweet  

 As a user I would like to like another user's tweet.

**Priority:** High 

**Risk:** Low 

**Story Points:** 5 

### Sub Stories: 

As a user I want to navigate to the desired tweet.  <br/>
As a user I want to be able to select the ‘Like tweet’ button.  <br/>
As a user I want to see the number of likes updated under the tweet.  <br/>

### Task Breakdown:  

[Work in progress]

* Create a "Like" button  <br/>
* Create a database that keeps track of who has liked which post  <br/>
 
### Acceptance Criteria:  

[Work in progress]

* A User who hits the like button will have the button light up. 

## User Story 5: Removing a Like  

 As a user I would like to remove a like from a tweet that I previously liked

**Priority:** Low 

**Risk:** Low 

**Story Points:** 6 

### Sub Stories: 
As a user I want to navigate to the desired tweet.  <br/>
As a user I want to be able to select the ‘Like tweet’ button.  <br/>
As a user I want to see my like removed from the post.  <br/>
As a user I want to see the number of likes updated under the tweet.  <br/>

### Task Breakdown:  

[Work in progress]

* Change the "Like" button to a toggle switch 

### Acceptance Criteria:  

[Work in progress]

* A User who unlikes a post the button will change back to black and white 

# Core Feature 3: Follow  

## User Story 6: Following another user  

As a user I want to be able to follow another user’s account.  

**Priority:** High 

**Risk:** Medium 

**Story Points** 6

### Sub Stories 
As a user I want to be able to navigate to the desired account I want to follow. <br/>
As a user I want to be able to select the account I want to follow and view their profile page. <br/>
As a user I want to be able to select the follow button on the account profile page. <br/>
As a user I want to be able to see the followed account's tweets and interactions on my feed <br/>

### Task Breakdown:  

* Create Accounts  <br/>
* Create simple profile page <br/>
* Create Account directory on homepage <br/>
* Create a "follow" button <br/>
* Update database table linking the two accounts together. <br/>
* Show the followed account in the users profile <br/>

### Acceptance Criteria:  
* The user can successfully navigate to the list of accounts. <br/>
* The user can successfully select the follow button under another users account <br/>
* The user can view the accounts they are following under there profile.  <br/>

## User Story 6: Unfollowing a user  

As a user I want to be able to unfollow a user that I am currently following.

**Priority:** Medium 

**Risk:**  Medium 

**Story Points** 6

 ### Sub Stories 
As a user I want to be able to navigate to the desired account I want to unfollow. <br/>
As a user I want to be able to select the account I want to unfollow and view their profile page. <br/>
As a user I want to be able to select the unfollow button on the account profile page. <br/>
As a user I want to no longer see the followed accounts interactions on my feed. <br/>

### Task Breakdown:  
[WIP]

### Acceptance Criteria:  
[WIP]

## User Story 7: Block user  

As a user I want to block a user and no longer see any content related to them.  

**Priority:** Low 

**Risk:** Medium 

**Story Points* 6

### Sub Stories
As a user I want to be able to navigate to the desired account I want to block. <br/>
As a user I want to be able to select the account I want to block and view their profile page. <br/>
As a user I want to be able to select the block button on the desired account profile page. <br/>
As a user I want to be unable to see the blocked account's tweets and interactions on my feed <br/>

### Task Breakdown:  

 [WIP]

### Acceptance Criteria:  

  [WIP]


# Extra Feature 4: Search Bar  

## User Story 8: Search Tweet 

As a user I want to be able to search for tweets on Twitter based upon a given search query. 

**Priority:** Medium  

**Risk:** Medium

**Story Points** 4  

### Sub Stories 

As a user I would like to be able to type a search query above the feed of tweets.
As a user I would like to hit the submit button and have the feed of tweets filtered down to the criteria given in the search query.

### Task Breakdown:  

* Build a search query form
* Create a get request that handles the user input and returns a filtered list of tweets
* Display the filtered list of tweets to the webpage

### Acceptance Criteria: 

* The user can successfully enter a search query into the search form.
* The form correctly filters based off of the given user input

## User Story 9: Searching Users   

As a user I want to be able to search for tweets on [website name] based upon the search query I type.   

**Priority:** Medium 

**Risk:** Low 

### Sub Stories 

### Task Breakdown:  

### Acceptance Criteria:  

## User Story 9: Searching Hashtags  

As a user I want to be able to search for posts with a specific hashtag on [website name] based upon the search query I type.  

**Priority:** Low 

**Risk:** Low 

### Sub Stories 

### Task Breakdown:  

### Acceptance Criteria:  


# Extra Feature 5: Profile Page  

As I user I want to be able view, edit, and modify my account page.   

**Priority:** High  

**Risk:** High  

## User Story 10: Login Screen  

As a user I would like to be able to click a login button and be taken to the login page to login as a user

**Priority:** High 

**Risk:** High

**Story Points** 7

### Sub Stories 

As a user I would like to be able to find and select the login button which redirects me to the login page
As a user I would like to securely pass my username and password into the login form, and have that verified with my account information
As a user if I pass the correct credentials I would like to be logged in and be able to interact as an authenticated user with the website.

### Task Breakdown: 

* Integrate the django login form into our database
* Add CSS to make the login page look similar to the rest of our website
* Verify if correct account information was given, and log the user into the website if so.
* Redirect the user to the previous page once logged in

### Acceptance Criteria:  

* The login form can successfully parse valid and invalid account information.
* Correct login information is verified with the database, and then the user is logged into the site.
* A user can not login with incorrect information.
* A user can log out at anytime using the logout button. 

## User Story 11: View Profile Page 

As a user I would like to view my own profile page or another user's profile page.

**Priority:** High 

**Risk:** High 

**Story Points** 4

### Sub Stories

As a user I would like to be able to select any username and be taken to their account page
As a user I would like to be able to view the users public account information (name, username, bio, profile picture)
As a user I would like to be able to view an accounts activity (tweets, likes, retweets, followers, and following)

### Task Breakdown:

* Build a unique URL for every profile page
* Build a profile page that can display all of the required account information and account activity
* Create a tab system within the profile page that allows the user to select between different types of account activity  

### Acceptance Criteria:  

* Clicking on a username will redirect the user to that profile page.
* The profile page displays all of the correct account information for a given user
* The user can select between the different account activity tabs, and only that specific user's account activity is shown.


## Bio (Name, Age, Description, Email)  

**Priority:** Low 

**Risk:** Medium  

### Task Breakdown:  

### Acceptance Criteria:  


## User Story 12: View and Edit Account Settings 

**Priority:** High 

**Risk:** High 

### Task Breakdown:  

### Acceptance Criteria: 