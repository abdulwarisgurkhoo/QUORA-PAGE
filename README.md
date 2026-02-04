## QUORA-PAGE
This project implements a complete set of RESTful services to manage the application's data.
📝 Quora Clone - RESTful API Implementation
A robust, community-driven Q&A platform built to demonstrate high-performance RESTful API architecture, CRUD operations, and Relational Data Modeling. This project replicates the core functionality of Quora, allowing users to share knowledge through structured questions and answers.
Key Features
User Management: Secure Authentication using JWT (JSON Web Tokens).

Question Hub: Users can create, edit, delete, and browse questions.

Interactive Answers: Real-time commenting and answering capabilities.

Content Engagement: Support for Upvoting/Downvoting to rank quality content.

Dynamic Search: Search questions by keywords or categories.

Tech Stack
Layer,Technology
Frontend,React.js / HTML5 / CSS3
Backend,Node.js / Express.js
Database,MongoDB / Mongoose (NoSQL)
Auth,JWT / BCrypt.js
API Testing,Postman / Hoppscotch

API Documentation:http://localhost:8080

Method,Endpoint,Description
GET,/questions,Retrieve all public questions
POST,/questions,Create a new question (Auth Required)
GET,/questions/:id,Get details of a specific question
PUT,/questions/:id,Edit a question (Owner only)
DELETE,/questions/:id,Delete a question (Owner only)

Answers:-
Method,Endpoint,Description
POST,/questions/:id/answers,Submit an answer to a question
GET,/questions/:id/answers,Fetch all answers for a question
PATCH,/answers/:id/upvote,Increase the vote count of an answer

Developed with ❤️ by ABDUL WARIS GURKHOO

LinkedIn: https://www.linkedin.com/in/abdul-waris-gurkhoo2324cukmr01/


