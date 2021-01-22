## MVP

### **User Story 1: Login**
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

1. Will the user enter a username or an email address to login?
* User will login with username
2. What routes should we use for login?
* The user will login at the ```/login``` route
3. Where should the user be redirected after login?
* The user will be redirected to the home page with a new session.
4. What happens if the user doesn't exist yet?
* Display the message "Login failed for the provided username and password"
5. What happens if the user enters the wrong password?
* Display the message "Login failed for the provided username and password"
6. Should this story include allowing a user to reset their password?
* No; could be a future feature.
7. Should logging in use session-based or use token-based authentication?
* session-based
8. How long should the user session last?
*  30 minutes of inactivity or the window is closed
9. How can I log out?
* Once the user is logged in, there will be a logout button in the nav bar that will end the session.

### **User Story 2: Register**
As an unauthorized user, I want to be able to register as a user for Aurora via a form, so that I can log in.


2. What information are we collecting from the user?
* We are collecting the username, email, and confirmed password
3. What does the UX look like? What does the form look like? How simple is it?
* A simple form 
4. Where should the user be redirected after signup?
* User should be redirected to the main page with a logged-in session.
5. What happens if the user has signed up previously? (what makes a user unique?)
* The user would not be allowed to use an existing username or email
6. What are the password requirements?
* Must have one special character, one digit, one capital letter, and one lowercase letter, and be at least 7 characters long.
7. What happens if the user's password isn't strong enough?
* Display a message that indicates the password does not fulfill the strength requirements.
8. Do we need a confirmation email?
* Not for MVP
9. What routes should we use for sign up?
* ```/signup```
10. What data do we need to store?
* Username, email, and hashed password

### **User Story 3: Demo User**
As an unauthorized demo user, I want to be able to tour the website without being required to create an account.

1. How does the demo user actually access the site without a login?
* On the login form you can select log in as demo user
2. What can they do on the site?
* Demo users can view and create questions, answers, and comments. Demo users can search and sort questions.
3. Do we need special routes for demo users?
* No
4. Any other demo-specific UI items?
* Not for MVP
5. What data do we need to store?
* Nothing

### **User Story 4: Asking a Question**
As an authorized user, I want to be able to ask a question (with a specific topic and expertise level) that will be posted publicly, so other authorized users can answer it.

1. Where on the site can you ask a question and where do they end up after submission?
* You can ask a question on every page. When you ask a question, you are redirected to the topic page for the topic you selected.
2. What routes do we need?
* ```/questions/new```
3. Is there a minimum (or maximum) question length?
* Yes. A question can be 100 characters long, and the additional context can be up to 300 characters.
4. How do I tag my question with a topic?
* You select the topic with a dropdown when you write the question.
5. How do I tag my question with an experience level?
* You select the experience level with a dropdown when you write the question.
6. Can they be deleted?
* Questions can be deleted.
7. Can you post an anonymous question?
* Not for MVP
8. How are we going to label who the post belongs to? 
* Label the questions with the username
9. What data do we need to store?
* userId, expertise, topic, title and question body

### **User Story 5: Answering a Question**
As an authorized user, I want to be able to post answers to other authorized users' questions, so that they have the right information.

1. Can any authorized user answer any question?
* Yes
2. Where can you answer a question?
* On the page for the question
3. What routes do we need to answer a question?
* ```GET /questions/:id```, ```POST /answers```
4. How are we going to label who the post belongs to? 
* Label by username
5. Will a user be notified that their question has received an answer (or answers)? 
* Not for MVP
6. Is there a minimum (or maximum) answer length?
* Yes, there is a minimum of 1 character, but no maximum length (i.e. not null).
7. What data do we need to store?
* message, userId, questionId

### **User Story 6: Commenting on Answers**
As an authorized user, I want to be able to comment on answers, so that I can ask for clarifications or further the conversation.

1. Where can you comment on an answer?
* On the answer page (```/answers/:id```)
2. What routes do we need to post comments?
* ```POST /comments```
3. How are we going to label who the comment belongs to? 
* Label by username
4. Will a user be notified that their answer has received a comment? 
* Not for MVP
5. Is there a minimum (or maximum) comment length?
* Yes, there is a minimum of 1 character, but no maximum length (i.e. not null).
6. What data do we need to store?
* message, answerId, userId

### **User Story 7: Search Questions**
As a demo or authorized user, I want to be able to search questions by keyword and sort the results by topic or expertise level, so that I can find questions that I'm interested in.

1. What does the search interface look like?
* A search bar 
2. Where is the search interface located on the window?
* Top right of nav bar
3. What are we searching in our database? 
* Searching for questions
4. How do we determine the relevance of results and how it would be ordered?
* By most recent

### **User Story 8: Sorting Searched Questions**
As a demo or authorized user, I want to be able to sort public questions by topics and expertise levels so that I can find questions that I'm interested in.

1. Can the user choose which questions are displayed?
* Yes, the user can choose which questions are displayed
2. Which sorting parameters are required?
* expertise and topic
3. Is there a default display when the user doesn't specify?
* The default display is all of the questions that are pulled in with the search query
4. What would the user interface be like for sorting? Drop down, arrow at top of column, etc?
* A dropdown that sorts by topic or expertise. 
 



## NICE TO HAVE

### **User Story 9: User Profile**
As an authorized user, I want to be able to log in to a dashboard or profile page that shows my individual posts and my experience level by topic, so that all of my activity is in one place.

1. What data do we need to store?
2. What does the display look like? 
3. Can I see other user profiles?
4. How many questions and answers can be displayed?
5. What might a user be able to easily access from their dashboard?

### **User Story 10: Upvotes**
As an authorized user, I want to be able to upvote a question or answer, so that all users can see which content is the most popular.

1. What data do we need to store?
2. Where would it be displayed?
3. Can you have negative votes?
4. Can a user vote more than once?
5. How would this impact the database?

### **User Story 11: Order Questions by Popularity**
As a demo or authorized user, I want to be able to sort questions and answers by popularity, so that I can see which content was the most helpful to other users.

1. What data do we need to store?
2. Is this an add-on to story #8?

### **User Story 12: Replies to Comments**
As an authorized user, I want to be able to reply to other users' comments, so that I can have better conversations.

1. What data do we need to store?
2. Do we want to limit the number of replies?
3. Can we downvote a user's comment?