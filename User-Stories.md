Welcome to the FriendZone wiki!
## 🙎‍♀️ Users

### Sign Up
* As an unregistered and unauthorized user, I should be able to sign up for an account.
* I should be able to click a sign up button and have a modal pop up where I can enter my  first name, last name, email or phone number, password, birthday and gender in a cleanly laid out form.
* After successfully signing up I should be logged in and redirected to my home page.
* When I enter invalid data, the form should not be able to submit and all of my validation errors are highlighted in red. My data should persist and all the errors should be displayed at once.



 ### Log in

* As a registered and unauthorized user, I should be able to log in to my account.
* After successfully logging in, I should be logged in and redirected to my home page.
* When I enter invalid credentials I should not be logged in and the form should show me a login error. 
* When I do not enter all required fields, I should not be able to submit the form and errors should appear on the required fields.


### Demo User

* As a unregistered and unauthorized user, I should be able to login as a Demo User.
* As a Demo User I should have full access to the site's features and functionality so that I can test the site without the need to log in or sign up. 


### Log Out

* As a logged in user, I should be able to log out via an easy to find log out button on the navigation bar.
* After successfully logging out I should be redirected to the login/signup landing page.
* I should be able to log out from any page.


## 📜 Posts

### Read - Posts

* As a logged in, authenticated user, I should be able to see my home page populated with the posts made by myself and my friends.
* As a logged in, authenticated user, I should be able to see any user profile page populated with all of the posts that user has made. 
* In each post I should see:
 * The Post author and date
 * The post's content and associated images
 * The post’s total number of likes
 * The users who have liked the post
 * The post’s total comments
 * The like/comment bar
 * I should be able to click on the user's name and be redirected to that Users profile page
 * When I click on "Comment", a modal of the post pops up and shows more comments


### Create - Post

* As a logged in, authenticated user, I should see a create post section at the top of my Newsfeed Homepage, that opens a modal to create a post.
* The post form should not submit until I enter some form of content.
* I should be able to make a new post with words and include images if I want to.
* I should be able to make a new post with no words and just an image.
* Once I post my post I should see it at the top of my newsfeed or timeline and it should be accessible on my friends newsfeeds. 

### Update - Post

* As a logged in, authenticated user, I should be able to edit my own posts.
* I should not be able to edit someone else's posts. 
* The option to edit a post should be displayed on my own post in the upper right corner of the post when clicking the edit post icon.
* When editing my posts I should see all of the posts' previous content pre-populated, so I don't have to start from scratch.
* Once I finish editing my post I should see my edited post at the top of the feed and the date should be updated. 


### Delete - Post
* As a logged in, authenticated user, I should be able to delete my own posts.
* I should not be able to delete someone else’s posts.
* The option to delete a post should be displayed on my own post in the upper right corner of the post when clicking the trash icon.
* Once I click the delete post link I should be prompted with a modal to confirm the delete.


## ✏️ Comments

### Read - Comments

* As a logged in user, for all comments I should see the author of the comment, then the comment content after that.
* When I click on the "Comment" button on the post, a post modal should pop up showing the full post and all the comments.
* ### Bonus - View Comments
	* Comment pagination, only the first 10 comments should display and if I want to see more comments I can click the see more link


### Create - Comment

* As a logged in user, I should be able to leave a comment on a post, I should be able to leave multiple comments if I want to and I should be able to comment on my own posts or other users' posts.
* At the bottom of the comments section for each post I should see a comment input with the placeholder text: “Write a comment…” prompting me to leave my comment there.
* I should be able to submit my comment by pressing enter or clicking the submit button, the form should not submit when the input field is left empty. 
* ### Bonus - Create A Comment
	* When I click the “Comment” button in the post bar my focus is brought to the comment input.
	* When I click the “Reply” link I should be able to leave a nested comment in reply to the author of the comment.
	* Reply Comments / nested comments

### Update - Comment

* As a logged in user, I should have access and be able to edit my own comments but not other users' comments. 
* The option to edit a comment should be displayed on my own comment when clicking the edit button.
* When editing my comments I should see all of the previous content pre-populated, so I don't have to start from scratch.
* Once I finish editing my comment I should see the post as it was before editing, with my updated comment.

### Delete - Comment

* As a logged in, authenticated user, I should be able to delete my own comments.
* I should not be able to delete someone else’s comments.
* The option to delete a comment should be displayed on my own comment when clicking the delete button.
* Once I click the delete comment link I should be prompted with a modal confirming the delete.
* Once I finish deleting my comment I should be able to see the post as it was without my comment.


## ❤️ Likes
* As a logged in user, I should be able to like and unlike a post
* The total likes should be shown on the post
* ### Bonus - Likes
	* Be able to like a comment
	* Use reactions instead of likes, be able to edit reaction - making it full CRUD
	* Hover over the likes and see the friends who liked it.


## 💃 Forced Friends

### Create - Add a Friend

* As a logged in user, I should be able to add a forced friendship between any user who I am not already friends with.
* I should be able to add a friend by clicking on an “Add Friend” button on the users profile page.
* Once I’ve made a forced friend the I should stay on the User profile's page but the button should change to "Unfriend".


### Read - View Friends

* As a logged in user, I should be able to view all of my friends, and my newsfeed should be populated with all of the posts from my friends.
* On any Users profile page, I should be able to see a selection of all of that user's friends.


### Delete - Unfriend

* As a logged in user I should be able to navigate to a user’s profile, click on the friends button and select “Unfriend” to delete that friend. 
* After confirming delete I should stay on the User's Profile page, but the "Unfriend" button will change to “Add Friend”.

