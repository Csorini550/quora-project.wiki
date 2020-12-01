# Login
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Questions
* Will the user enter a username or an email address to login?
  > User will login via username and password

* What routes should we use for login?
  > User will login via /login route

* Where should the user be redirected after login?
  > User will be redirected to the / homepage

* Will we allow OAuth authentication via a third party?
  > Not yet -- maybe in a future story

* What happens if the user doesn't exist yet?
  > Display the message Invalid Login :( please try again.

* What happens if the user enters the wrong password?
  > Display the message Invalid Login :( please try again.

* Should this story include allowing a user to reset their password?
  > Not yet -- maybe in a future story

* Should logging in use session-based or use token-based authentication?
  > We will use session-based auth for now

## Acceptance Criteria
1. Given that I'm a logged-out user and
* When I'm on the /login route
* Then there will be a login form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.
4. When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
* Then I will be redirected to the homepage at the / route.
5. Given that I am a logged-in user
* When I refresh the homepage at the / route
* Then I will still be logged in
6. Given that I am a logged-out user
* When I try to navigate to the homepage at the / route
* Then I will be redirected to the /login route

# Signup
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access sink overflow.

## Questions
Will the user enter a username and an email address to signup?
Will we confirm their password during signup?
What routes should we use for signup?
Where should the user be redirected after signup?
Will we allow OAuth authentication via a third party?
What happens if the user with the username or email already exists?
What happens if the user enters the wrong password confirmation?
## Acceptance Criteria
Given that I'm a user who has not signed up yet and
When I'm on the /signup route
Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
Then at the top of the form, I will see a red message User with that email or username already exists.
When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
Then at the top of the form, I will see a red message Password must be at least 6 characters long.
When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
Then I will be redirected to the homepage at the / route.
Given that I am a user that just signed up
When I refresh the homepage at the / route
Then I will still be logged in
# Demo User
As a first-time user who just wants to demo sink overflow, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access sink overflow without having to go through the trouble of creating a new account.

## Questions
*Where would user's have the option to log in as demo user.

In the login form there will be a button to alternatively login as the demo user.

## Acceptance Criteria
Given that I’m a first-time user on Sink Overflow and want to demo the site without having to make an account
When I’m on the log-in page, confronted by the blank “email” and “password” fields, and I click on the button that says “demo user login”
Then I will be logged in as a “demo user” and redirected to the homepage at the / route.
# Logout
As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

## Acceptance Criteria
Given that I want to log out of my session to prevent other users on the device from accessing my account
When I go to the navigation bar and click the log out button
Then I am logged out of my session and the next user will be able to log into their account without having access to mine.

# Create Questions
As a logged-in user, I want to be able to post questions so that I can get answers from the community.

## Questions
Will I be able to attach images to my question?
Yes a user will be able to add images.

Where will I be redirected after the question is posted?
You will be redirected to the question's page.

Will I be shown a confirmation message when I attempt to post a question?
No, not yet.

Where will I be inputting my question's title and content?
Title will go into a text input and the content will go into a text area input.

Will there be a cancel button that redirects you away from the form?
Yes, it will redirect you back to the last page you were on.

Will there be a separate page for the form?
Yes.

How will the users access this page?
Through a button/link in the main nav menu.

## Acceptance Criteria
Given that I'm a user who is not signed in
You would be redirected to the /log-in page
When I try to submit a form with no title *You will get an error message of "Title Required"
When I try to submit a form with no content
You will get an error message of "Content Required"
Given that I submit a form with a title that is more than 50 characters long.
You will get an error message of "Title is too long, should not be more than 50 characters long."
Given that I submit a form with an acceptable value for title and content.
You will be redirected to the question's page.
# Remove Questions
As an authorized user, I want to be able to delete my questions so that they and related data can no longer be accessed.

## Questions
Will there be a delete question button under every question?
No, there would only be a delete button for question of which you are the owner.

Where will the delete button reside?
Within the question's page.

Will there be a confirmation for deleting questions?
Yes, once users confirm that they want to delete their question they will be redirected to the "/" page.

What will happen if user's decline the confirmation?
User's will stay on the question's page.

What will happen to the related data for the question(answers, votes, comments)
All related data will be deleted

## Acceptance Criteria
Given that I try to remove a question that is not my own?
This will not be possible as the delete button will only show up if it is your own question.
Given that I try to go to a removed question's page
Page Not Found
# Edit Questions
As an authorized user, I want to be able to edit my questions so that it's content/title will change.

## Questions
Will I be able to edit the title of the question?
Yes, the title field is editable.

Will I be able to edit the content of my question?
Yes, the content field is editable.

Will I be shown confirmation?
No

Where will the edit button reside?
In the question's page

Once I press the edit button where will I go?
You would be redirected to a form with values already filled in.

How will I save my edits?
There will be a save button at the end of the form which would redirect you to the question's page.

Will I be able to cancel my request?
There will be a cancel button at the end of the form which would redirect you back to the question's page.

## Acceptance Criteria
Given that I try to edit a question that is not my own? *This will not be possible as the edit button will only show up if it is your own question.
When I try to submit a form with no title *You will get an error message of "Title Required"
When I try to submit a form with no content
You will get an error message of "Content Required"
Given that I submit a form with a title that is more than 50 characters long.
You will get an error message of "Title is too long, should not be more than 50 characters long."
Given that I submit a form with an acceptable value for title and content.
You will be redirected to the question's page.

# View Questions
As an unauthorized user, I want to be able to view questions on the home page.

## Questions
How would those questions be ordered?
The questions will be ordered by vote Count exclusively....for now.

What data will be shown for questions on the home page?
We will show the voteCount, title, question, and the username of the person who created it, and the amount of answers it has.

Is the feed filterable or will it just show top questions of all time?
That can come later.

If I click on question where would I go?
To the question's page.

Will I see answers and comments and upvotes/downvotes on the question's page.
Yes that is essential.

If I am the owner of the question, will my question page look different?
Yes, you will have actions available on your question.

If i am an unauthorized user will I be able to add answers, comments. or vote?
No, you will be redirected to the /log-in page.

How many questions are we going to show on the homepage?
Top 25

Will I be able to see the answer for that question?
Yes but not on the feed you'd have to go to the individual question.

## Acceptance Criteria
Given that I am logged in?
You will have the ability to view as well as create edit and delete questions.
Given that I am not logged in
You will only have the ability to view/read.
# Answers
As a logged-in user, I want to be able to answer questions so that I can help the community.

## Questions
Will I be able to attach images to my answers?
Yes a user will be able to add images.(talk it with the group)

Where will I be redirected after the answer is posted?
You will be redirected to the question's (id) page.

Will I be shown a confirmation message when I attempt to post an answer?
No.

Where will I be inputting my answers content?
content will go into a text area input.

Will there be a cancel button that redirects you away from the form?
Yes, it will redirect you back to the last page you were on.

Will there be a separate page for the form?
Yes.

Will there be a char limit to post my answers
Yes decide with the group

If I am not logged in when trying to create a answer where will I be redirected?
To the /log-in route

## Acceptance Criteria
Given that I'm a user who is not signed in
You would be redirected to the /log-in page
When I try to submit a form/answer with no content *You will get an error message of “Content Required"
Given that I submit a form/answer with max characters long.
You will get an error message of “Answer is too long, should not be more than max(decide) characters long."
Given that I submit a form with an acceptable value for title and content.
You will be redirected to the question's page.
## Remove Answers
As an authorized user, I want to be able to delete my questions so that they and related data can no longer be accessed.

## Questions
Will there be a delete question button under every answer?
No, there would only be a delete button for answers you own.

Where will the delete button reside?
Within the question's page but near the answer

Will there be a confirmation for deleting answers?
Yes, once users confirm that they want to delete their answers they will be redirected to the question/id page?

What will happen if user's decline the confirmation?
User's will stay on the question/id page where they can answer again if they want

What will happen to the related data for the answers(votes, comments)
All related data will be deleted votes, answer counts will be adjusted

## Acceptance Criteria
Given that I'm a user who is not signed in
There will be no delete button for that answer
Given that I'm a user who is signed in and is not the owner of the answer.
There will be no delete button for that answer
Given that I'm a user who is signed in and is the owner of the answer.
There will be delete button for answer that you have written
Given that I'm a user who is signed in and is the owner of the answer and I try to delete.
will get a confirmation popup window. Once they confirm answer will be deleted.
Given that I'm a user who is signed in and is the owner of the answer and I try to delete and do not confirm.
I will be redirected to the last page where i was
Once answer is deleted
Answer count and feed will update accordingly
# Edit Answers
As an authorized user, I want to be able to edit my answers so that it's content will change.

## Questions
Will I be able to edit the answer?
Yes, the content field is editable.

Will I be shown confirmation?
No

Where will the edit button reside?
In the question/id>>answer>>edit button

Once I press the edit button where will I go?
You would be redirected to a form with values already filled in.

How will I save my edits?
There will be a save button at the end of the form which would redirect you to the question/id page.

Will I be able to cancel my request?
There will be a cancel button at the end of the form which would redirect you back to the question/id page.

## Acceptance Criteria
Given that I'm a user who is not signed in
There will be no edit button for that answer
Given that I'm a user who is signed in and is not the owner of the answer.
There will be no edit button for that answer
Given that I'm a user who is signed in and is the owner of the answer.
There will be edit button for answer that you have written
Given that I'm a user who is signed in and is the owner of the answer and I try to edit.
will get a confirmation popup window. Once they confirm answer will be edited.
Given that I'm a user who is signed in and is the owner of the answer and I try to edit and do not confirm.
I will be redirected to the last page where i was. edit history(form field) will not be saved
Once answer is edited
Answer with updated content will update accordingly
# View Answers
As an unauthorized user, I want to be able to view questions on the home page.

## Questions
How would those answers be ordered?
The answers on the question/id page will be ordered by vote Count.

When an answer is downvoted or upVoted will the ordering get adjusted immediately?
yes

What data will be shown for answers on the /question/id page for the owner of answers?
Will show the voteCount, answer, and the username of the person who answered it, edit and delete button.

What data will be shown for answers on the /question/id page for the NOT-owners of answers?
Will show the voteCount, answer, and the username of the person who answered it.

Will I see comments and upvotes/downvotes on the question/id>>answer page.
Yes .

If i am an unauthorized user will I be able to view answers, comments. or vote?
Yes .

## Acceptance Criteria
All the users will be able to view the answers irrespective of if they are signed in or not.

# Votes question (UP/DOWN)
As an authorized user, I want to be able to upVote/downVote a question so that I can show that I like/not-like it anymore

## Acceptance Criteria
TO DO

## Questions
How will I be able to downVote and upVote a question?
there will be a downVote button and upVote button on every question on the home page

Where will I be redirected after I vote?
no redirection, user stays on the same page. However count of upVote and downVote changes

After I vote does the count changes?
yes total count of upVote and downVote get adjusted accordingly

Can I vote on my question?
No

## Acceptance Criteria
Given that I'm a user who is not signed in
There will be no UP/DOWN vote for questions
Given that I'm a user who is signed in and is not the owner of the question.
There will be UP/DOWN vote for that question
Given that I'm a user who is signed in and is the owner of the question.
There will be no UP/DOWN vote for that question
Given that I'm a user who is signed in and is the NOT owner of the question and I UP/DOWN vote a question.
UP/DOWN vote count for that question will be updated.
Given that I'm a user who is signed in and is the NOT owner of the question and after I UP/DOWN vote a question.
You will stay at the same page. Vote count will update.
Given that I'm a user who is signed in and is the owner of the question and I try to change the vote.
If you had up voted a question, you will see down vote and vice versa.
Once vote is changed
vote count update accordingly

# Votes answer (UP/DOWN)
As an authorized user, I want to be able to upVote/downVote a answer so that I can show that I like/not-like it anymore

## Questions
How will I be able to downVote and upVote an answer?
there will be a downVote button and upVote button on question/id >>answer

Where will I be redirected after I vote?
no redirection, user stays on the same page.

After I vote does the count changes?
yes total count of upVote and downVote get adjusted accordingly

Can I vote on my answer?
No

## Acceptance Criteria
Given that I'm a user who is not signed in
There will be no UP/DOWN vote for answer
Given that I'm a user who is signed in and is not the owner of the answer.
There will be UP/DOWN vote for that answer
Given that I'm a user who is signed in and is the owner of the answer.
There will be no UP/DOWN vote for that answer
Given that I'm a user who is signed in and is the NOT owner of the answer and I UP/DOWN vote a answer.
UP/DOWN vote count for that answer will be updated.
Given that I'm a user who is signed in and is the NOT owner of the answer and after I UP/DOWN vote a answer.
You will stay at the same page. Vote count will update.
Given that I'm a user who is signed in and is the owner of the answer and I try to change the vote.
If you had up voted an answer, you will see down vote and vice versa.
Once vote is changed
vote count update accordingly

# Bonus: Votes comment (UP/DOWN)
As an authorized user, I want to be able to delete upVote/downVote a comment so that I can show that I do like/not-like it anymore

How will I be able to downVote and upVote a comment?
there will be a downVote button and upVote button on question/id >>comment or question/id>>answer>>comment

Where will I be redirected after I vote?
no redirection, user stays on the same page.

After I vote does the count changes?
yes total count of upVote and downVote get adjusted accordingly

Can I vote on my comment?
No

Will I be able to downvote and upvote my own answer
No, decide with the group (are we doing this with question?)

Acceptance Criteria
TO DO

# Comment
## Create Comment
As an authorized user I want to be able to make a comment under answers so I can communicate my thoughts on the answer.

## Questions
How will I be able to make a comment?
There will be a button on each answer to make a comment

What will happen when I press a button?
A form will appear under the answer

What kind of form will it be?
It will be a text area form at first.

## Acceptance Criteria
Given a logged in user
There will be a create comment button
Given a unauthorized user
There will not be a create comment button
# Edit Comment
As an authorized user I want to be able to edit comments that I have posted so that I can revise things I have said

## Questions
How will I be able to edit a comment?
There will be a button next to each of your comments

What will happen when I press the button?
A form will populate where your comment is currently.

What kind of input will the form have?
The form will have a text area input for content.

## Acceptance Criteria
Given a logged in user who "owns" the comment
There will be a edit button
Given a unauthorized user
There will not be a edit button
Given a user who does not "own" the comment
There will not be a edit button

# Delete Comments
As a authorized user I want to be able to delete my comments so that they aren't available for viewing.

## Questions
How will I delete a comment?
You'll be able to click a button next to your comment.

What will happen when I click the button?
The comment will be deleted and the page will reload.

If I am not logged in when trying to create a comment where will I be redirected?
To the /log-in route

## Acceptance Criteria
Given a logged in user
There will be a delete button
Given a unauthorized user
There will not be a delete button
Given a user who does not "own" the comment
There will not be a delete button

# Read Comments
As a user I want to be able to see comments from all users on a given answers so that I can see what the community is saying.

## Questions
Will non-logged in users be able to see comments?
Yes

Where will the comments be seen?
They will be seen below it's given answer.

## Acceptance Criteria
All users will be able to read comments at /questions/:id