# Worksy - Project Proposal

Worksy is a web application that allows students to offer their services to potential clients.

### Vision
In a world where many students face challenges due to limited experience and professional networks, Worksy emerges as an indispensable solution. Worksy is committed to bridging the gap between students seeking valuable work opportunities and business owners in need of specialized services.

### Summary
Within the Worksy platform, students can showcase their skills and proficiencies, enabling clients to select the best candidate for their needs. Through connections with forward-thinking business owners and entrepreneurs, students not only experience financial growth but also enrich their professional journey. The main feature of our application is the ability to do a robust search, allowing users to easily discover products or services by applying filters and sorting options. Posting on Worksy is crucial for communication between users, providing a platform to create listings, ask questions, negotiate, and leave reviews. Users can personalize their accounts to manage posts, chats, and bookmarks. The chat feature facilitates seamless interaction between students and clients. Lastly, the review system benefits both students and clients; it benefits students by building a positive work history and it benefits clients by establishing trust in their choice of service providers.

### Stakeholders

#### Students and Alumni

Students want to use their skills and knowledge learnt in school to work for people in need of their services. Using our platform they are more likely to be connected with potential client.

#### Business owners
Business owners in need of specific services can easily find well-equipped students through Worksy, making it convenient to address their business needs

#### Entrepreneurs
Entrepreneurs looking for specialized skills to support their ventures can look into Worksy's network of skilled students, helping them achieve their goals more efficiently.

### Core Features
1. Search

    The search function is a fundamental and core feature for any marketplace application, as it plays a critical role in ensuring users can find the products or services that they are looking for. Our search function will be easy to find, it will be displayed within the application’s home screen near the top right corner of the webpage. Users will be able to filter their searches by applying price ranges, locations, categories, conditions, and more. Users will also be able to sort search results based on relevance, price, ratings, and age of listings.
2. Post

    Post is another important feature as it facilitates communication and transactions between users. Posts will allow users to create detailed listings for the products and services they wish to buy or sell. Users will be able to include information such as titles, descriptions, prices, and images within their posts. Each post will serve as a communication hub between the buyers and sellers. Users can ask questions, negotiate prices, or request additional information directly within the post. Posts also contain all of the ratings and reviews for the services offered in the post.  
3. Account Management

    An account is an important feature in any application where you need to differentiate between users. In our application, this feature is required as users should only be able to update or delete postings that they created. Additionally, users should only see the posts that they have bookmarked as well as chats that they are a part of. This feature will give users the ability to control what information they reveal to other users and allow them to maintain and control their privacy on the application. The account will contain minimal personal information such as First name, Last name, email, username, and password in addition to their posts, chat history, and reviews that they have posted.
4. In-app messaging

    The chat is important for our application as our site is designed to connect students who have skills or hobbies with buyers who want to enlist their help. Given that we anticipate some of the postings to be about building or designing something customized to the requester's desires, we expect that many of the postings will require lots of communication. The plan is for the chat feature to support one-on-one chats. The goal is to make it so that within a post you can create a chat with the posts creator in one click so that it is very easy to start a conversation. Then once the chat is created you will be able to send and receive messages to and from the post creator. There will also be one central location where you can view all of your ongoing chats so that they are easy to find. Chats will also be designed so that messages are only sent to the accounts that are linked to the chatroom and not to any other accounts. 
5. Review

    The review feature is important for our application as it gives the users a chance to rate the finished product that they receive. If the review is negative it will give the reviewee insight into what they need to work on and if the review is positive then it will not only encourage them to continue but also encourage others to view their post. The Review feature will contain both a rating and a comment component. The rating will be based on a five-star system in which 5 stars is the best possible rating with 1 star being the worst. The comment feature will be free-form with a character restriction of 255 characters. In a post at a quick glance of the review feature, you will be able to see the average rating along with a breakdown of how many ratings of 1, 2, 3, 4, and 5 stars. In addition, you will see the comments and ratings of all reviews connected to the corresponding post from newest to oldest.
6. Load balancing

    We will add load balancing to help meet the non-functional requirement of being able to respond to 100 users placing 1,000 requests per minute. This feature is critical for our application to function in a real-world setting as it would need to be able to handle hundreds of users and thousands of requests in order for it to be practical. I believe this as the university has thousands of students and the plan for our application is not to remove alumni so the user base will continue to grow year after year. More users means more requests and if our application is a success then during peak hours it would be expected to exceed 100 users and should be able to handle thousands of requests, especially the chat feature.

### Technologies
1. React - framework for user interface
2. Node.js - runtime environment to execute server-side code
3. Express.js - backend framework for RESTful APIs
4. MongoDB - database 

### User Stories
1. **Search**
    * As a potential customer,  I want to be able to search for a service by keyword so I can find relevant freelancers.

      Acceptance Criteria:
        * Given I am in the role of a logged-in-user the search bar should be visible on the homepage.
        * Given I am in the role of a logged-in-user when I click on the search bar and begin typing then I should see the characters I type appear in the search bar.
        * Given the search bar contains text when I press the 'Enter' key or click the 'Search' button then the platform should display relevant results.
    * As a potential customer,  I want to be able to search for a service by category so I can find relevant freelancers. 

      Acceptance Criteria:
        * Given I am in the role of a logged-in-user, and I have searched for a service the top 10 category buttons should be visible on the homepage.
        * Given I have searched for a service, when I click on one of the top 10 categories then the web application will navigate to that category's corresponding page.
        * Given I have searched for a service, when I open the side menu I should see a button labeled category.
        * Given I have opened the side menu when I click on the button labeled Categories then it will take me to the Categories page which will default to having the top category selected.
        * Given I am on the Categories page then the currently selected categories should be highlighted or coloured.
        * Given I am on the Categories page when I click on a new option in the top menu then the page should update accordingly.

2. **Post**
    * As a logged-in user, I want to be able to create my own service offering to attract potential customers.

      Acceptance Criteria:
        * Given I am a logged-in user on any page then I should be able to see a ‘+’ icon in the bottom left corner.
        * Given I am a logged-in user when I click on the '+' icon a dialog box should open titled 'Create new service'.
        * The dialog box titled 'Create new service' should contain fields for category, price, title, and description.
        * Of the fields in the 'Create new service' dialog box the category, title, and description fields are required and the price field is optional. 
        * Given the 'Create new service' dialog box is open when all required fields have been filled in then the submit button should become enabled.
        * Given the 'Create new service' dialog box is open and all required fields have been filled in when I click the submit button then I should see a confirmation message stating that the post was successfully created.
        * Given I am on the My Services page then I should be able to view the services I have created.

    * As a logged-in user, I want to be able to make changes to my service offering so that my offered services are up to date.

      Acceptance Criteria:
        * Given I am a logged-in user on the My Services page and I have created at least one service then I should see a ‘pen’ icon on every service I have created.
        * Given I am on the My Services page when I click the pen icon a dialog box should open titled ‘Service’.
        * The 'Service' dialog box should contain the fields: price, title, description, and category and they should all be editable fields that contain their current value.
        * Given I have an open 'Service' dialog box when I click the save button then I should see a confirmation message stating that the service titled title has been successfully updated.
        * Given I have edited a service when I view that same service then the edits I made should be reflected in that service.

    * As a logged-in user, I want to be able to delete my listing so that if I decide to stop offering services I don't have to worry about people trying to contact me.

      Acceptance Criteria:
        * Given I am a logged-in user on the My Services page and I have created at least one service then I should see a ‘bin’ icon on every service I have created.
        * Given I am on the My Services page when I click the bin icon a confirmation prompt should open titled ‘Delete Service'.
        * Given I have an open confirmation prompt titled 'Delete Service' when I click the 'OK' button then I should see a message confirming that the service titled title has been deleted.
        * Given I have confirmed the delete action and received the confirmation message when I view the 'My Services' page then the deleted service should no longer be present on the 'My Services' page or anywhere else in the application.
        * Given I have an open confirmation prompt titled 'Delete Service' when I click the 'Cancel' button or when I click outside of the confirmation prompt then the popup should close and the service should not be deleted.
        * Given I have canceled the delete action when I view the 'My Services' page then the service that was almost deleted should still be present on the 'My Services' page.

3. **Account Management**
    * As a new user I want to be able to create an account to ensure that my content and interactions are kept private.

      Acceptance Criteria:
        * Given I am a new user when I navigate to the website I should land on a login page.
        * Given I am on the login page then I should see a create account button.
        * Given I click on the create account button then a form should appear asking for some basic profile information including First Name, Last Name, Email, Username, and Password.
        * There should be text below the password field stating that passwords must have a length of at least 8 characters and must contain at least one uppercase and a special character.
        * The form should have validation for the email field confirming that the entered text is in the correct format. There should also be validation that the username is unique. As well as that the Password meets the minimum requirements listed above.
        * Given the form has been filled out correctly when the submit button is clicked then the account will be created and the user will be logged in.
        * Given the form fails validation when the submit button is clicked then the account will not be created, an appropriate error message will be displayed and the fields that failed validation will be outlined in red.

    * As an existing user I want to be able to log in to my account so that I only see the content relevant to me.

      Acceptance Criteria:
        * Given I am an existing user and my account is logged out then when I navigate to the website I should land on the login page.
        * I should see a field for my username and a field for my password as well as a login button.
        * Given I have filled in a valid username and password when I click login my account will be logged in a cookie will be set and I will be navigated to the homepage. 
        * Given I have filled in an invalid username or password when I click login the message “The username or password provided is incorrect.”

    * As an existing user I want to be able to view and update my account information.

      Acceptance Criteria:
        * Given I am a logged-in user on the homepage when I open the side menu I should see a button titled "My Account".
        * Given I have opened the side menu when I click the button titled "My Account" I should be taken to the "My Account" page.
        * On the My Account page I should see my current account information i.e. First Name, Last Name, Email, and Username the password should not be shown.
        * Each piece of account information will have a label and a text field followed by an update button.
        * Given you have changed your First Name, Last Name, Email, or Username when you click update the field will be validated if the validation passes then the change will be saved and a confirmation message will be displayed otherwise an appropriate error message will be displayed.

    * As an existing user I want to be able to easily find the services I have created.

      Acceptance Criteria:
        * Given I am a logged-in user on the homepage when I open the side menu I should see a button titled "My Services".
        * Given I have opened the side menu when I click the button titled "My Services" I should be taken to the "My Services" page.
        * On the My Services page I should see all of the services I have created.

    * As a logged-in user I want to be able to log out when I am finished on the application to ensure my account is secure.

      Acceptance Criteria:
        * Given I am a logged-in user when I open the side menu I should see a button titled "logout".
        * Given the side menu is open when I click "logout" my session should be destroyed and I should be redirected to the login page.

4. **In-app messaging**
    * As a logged-in user, I want to be able to message potential buyers or potential sellers to inquire about a service.

      Acceptance Criteria:
        * Given I am a logged-in user on the homepage when I open a post I should see a "Start Chat" button in the bottom left corner.
        * Given I am viewing a post when I click the "Start Chat" button a chat between me and the post creator is created and I am redirected to the new chat room.
        * Inside the chat room at the bottom of the screen there will be a text field where you can type messages of at most 255 characters and to the left of the text field is a "send" button. 
        * Given I am inside a chat room when I click "send" the message will be added to the chat history of this chat appearing directly above the text field.
        * Given I am inside a chat room when I click the "X" button the chat room will close and I will be sent back to the last page I was on.

    * As a logged-in user, I want to be able to view my chat history so I have a record of my messages.

      Acceptance Criteria:
        * Given I am a logged-in user on the homepage when I open the side menu I should see a button titled "Chat".
        * Given I have opened the side menu when I click the button titled "Chat" I should be taken to the "Chat" page.
        * On the Chat page I should see a list of all of my current chats.
        * Each Chat listing should show the username of the other person in the chat.
        * Given I am on the Chat page when I click on one of the Chat listings then I will see the last 10 messages sent or received in that chat.
        * Messages you send will have a colored background and messages you receive will have a gray background.
  
    * As a logged-in user, I want to be able to see when I have received a message so I can be up to date with my communications.

      Acceptance Criteria:
        * Given I am a logged-in user on the homepage then I should see a bell icon.
        * Given I am on the homepage when I receive a new message an exclamation mark will appear near the bell to indicate new messages.
        * Given I am on the homepage when I click on the bell icon I will be redirected to the chat page.
        * On the Chat page chats with new messages should have a new tag.

    * As a logged-in user, I want to be able to delete conversations I no longer need so that I only see the relevant conversations.

      Acceptance Criteria:
        * Given I am a logged-in user on the Chat page and I have at least one chat then I should see a ‘bin’ icon on every chat.
        * Given I am on the Chat page when I click the bin icon a confirmation prompt should open titled ‘Delete Chat'.
        * Given I have an open confirmation prompt titled 'Delete Chat' when I click the 'OK' button then I should see a message confirming that the Chat has been deleted.
        * Given I have confirmed the delete action and received the confirmation message when I view the 'Chat' page then the deleted chat should no longer be present on the 'Chat' page.
        * Given I have an open confirmation prompt titled 'Delete Chat' when I click the 'Cancel' button or when I click outside of the confirmation prompt then the popup should close and the Chat should not be deleted.
        * Given I have canceled the delete action when I view the 'Chat' page then the Chat that was almost deleted should still be present on the 'Chat' page.

5. **Review**
    * As a buyer, I want to be able to post reviews of the services I have used so that I can provide feedback to the seller.

      Acceptance Criteria:
        * Given I am viewing one of the posts that I have used then I should see an add review section in the bottom right corner of the screen.
        * The add review section will contain 5 stars that when clicked will determine the rating followed by the comment text box with a maximum of 255 characters and an "Add Review" button.
        * Given I click the "Add Review" button then a new review is posted if and only if both the rating and the comment are filled in.

    * As a seller, I want to be able to see how others responded to my service.

      Acceptance Criteria:
        * Given I am viewing one of the posts that I created then I should see the reviews along the right side of the screen.
        * At the top of the review section will be the average rating of all the reviews for that post directly below that will be a breakdown of the number of 1, 2, 3, 4, and 5-star ratings following this will be a list of all of the individual reviews. 
        * Each review will contain a rating out of 5 stars, a comment, and the username of the review creator.

    * As a potential buyer, I want to be able to see how others felt about a service before I start using that service.

      Acceptance Criteria:
        * Given I am logged in on the homepage then at the bottom of each posting the average rating is displayed.
        * Given I am viewing one of the posts that I am interested in then I should see the reviews along the right side of the screen.