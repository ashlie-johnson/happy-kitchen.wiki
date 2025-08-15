### Must-haves
* Database; each entry is a recipe
* Use kitchenOwl recipe scraper
* Database functionality:
   * custom tags, filters based on tags
   * ~~maybe postgreSQL or cloud firestore noSQL?~~
* Website is smooth and simple
* ability to collaborate on same recipe database--user login? do we need multiple databases? does kyle want his own?

### Nice to haves
* google oauth

### Basic organization
React, MongoDB, Express, Node.js, javascript
view, controller (don't need model because using mongo)
use swagger api cuz self-documenting is cool
possible organization of database--
* 1 cluster
   * 1 database
      * each user gets a collection of their recipes in the database

### Potential tech stack (from Google AI)
Building a React application with MongoDB typically involves the MERN stack (MongoDB, Express.js, React, Node.js). Here's a suite of tools commonly used: 
Backend (Node.js & MongoDB): 

* Node.js: The JavaScript runtime environment for your backend server. 
* Express.js: A minimalist web framework for Node.js, used to build your API and handle routing. 
* MongoDB: The NoSQL database for storing your application data. 
* Mongoose: An Object Data Modeling (ODM) library for Node.js and MongoDB, providing schema-based solutions to model your application data and interact with MongoDB. 
* MongoDB Compass: A free, interactive GUI tool for querying, optimizing, and analyzing your MongoDB data. [[1](https://www.mongodb.com/products/tools/compass#:~:text=Compass%20is%20a%20free%20interactive%20tool%20for,built%20by%20%E2%80%94%20and%20for%20%E2%80%94%20MongoDB.)]  
* CORS: A Node.js package to enable Cross-Origin Resource Sharing, preventing issues when your frontend (React) and backend are on different origins during development. 

Frontend (React): 

* React: The JavaScript library for building your user interface. 
* Vite or Create React App: Build tools for setting up and managing your React project. Vite is generally faster for development. 
* State Management Library (Optional): 
	• Redux: For complex global state management. 
	• React Query (TanStack Query): Excellent for managing server-side state and data fetching. 

* Component Library (Optional): 
	• Material UI: A popular React UI framework based on Google's Material Design. 

* Axios or Fetch API: For making HTTP requests from your React application to your Node.js backend. 
* React Router: For handling client-side routing within your React application. 

Development & Quality: 

* VS Code: A popular and highly customizable code editor. 
* ESLint & Prettier: For code linting and formatting, ensuring code consistency and quality. 
* Nodemon: A utility that automatically restarts your Node.js server when file changes are detected, improving development workflow. 

Authentication (Optional): 

* Next-Auth or Passport.js: Libraries for handling authentication and authorization in your application. 

This suite provides a comprehensive set of tools for developing a robust and scalable React application with MongoDB as the database. 

AI responses may include mistakes.

[1] [https://www.mongodb.com/products/tools/compass](https://www.mongodb.com/products/tools/compass#:~:text=Compass%20is%20a%20free%20interactive%20tool%20for,built%20by%20%E2%80%94%20and%20for%20%E2%80%94%20MongoDB.)

## Plan of action
1. do react research, download it
2. figure out folder structure in github
3. skeleton database--structure
4. swagger api
5. design frontend
    design mobile view first, then expand to large view
6. figure out collaboration--joint account so can access same collection?