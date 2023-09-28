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

### Technologies
1. React - framework for user interface
2. Node.js - runtime environment to execute server-side code
3. Express.js - backend framework for RESTful APIs
4. MongoDB - database 

### User Stories
1. **Search**
    * As a potential customer,  I want to be able to search for a service by keywords so I can find relevant freelancers.
    * As a potential customer,  I want to be able to search for a service by categories so I can find relevant freelancers. 

2. **Post**
    * As a logged-in user, I want to be able to create my own service offering to attract potential customers.
    * As a logged-in user, I want to be able to make changes to my service offering so that my offered services are up to date.
    * As a logged-in user, I want to be able to delete my listing so that if I decide to stop offering services I don't have to worry about people trying to contact me.
3. **Account Management**
    * As a new user I want to be able to create an account to ensure that my content and interactions are kept private.
    * As an existing user I want to be able to log in to my account so that I only see the content relevant to me.
4. **In-app messaging**
    * As a logged-in user, I want to be able to message potential buyers or potential sellers to inquire about a service.
    * As a logged-in user, I want to be able to view my chat history so I have a record of my messages.
    * As a logged-in user, I want to be able to see when I have received a message so I can be up to date with my communications.
    * As a logged-in user, I want to be able to delete conversations I no longer need so that I can only see the relevant conversations.
5. **Review**
    * As a seller, I want to be able to see how others responded to my service.
    * As a buyer, I want to be able to post reviews of the services I have used so that I can provide feedback to the seller.
    * As a potential buyer, I want to be able to see how others felt about a service before I start using that service.
