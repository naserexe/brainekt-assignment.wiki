# Welcome to the Task-1 Documentation

## Purpose of this project:
It's a pricing calculator react app that will calculate the total price based on the feature you select on this app. There is a bunch of website features listed on the app and you can choose from them using the checkbox and slider. Also, there is a user form in the first section that any user can fill-up and submit, After submitting the form an email will be sent to that user and save the user data to the database.

## Used Technology
* React
* Express
* MongoDB

## Client/Frontend Description:
* The client is built with React.js
* ContextAPI for managing state
* Material-UI styled-components for designing UI
### Functionality Implementation
This application has two functionality
1. User can select or remove website feature using checkbox or slider
2. User can submit a form. After submitting the form an email will be sent to the user and save user data to a NoSQL database
* Number-1 feature Implementation
   - Add new feature using **Checkbox**
     - `Step-1: IF newFeature already exists in the featureList array?`
     - `Step-2: IF exists THEN remove it from the list`
     - `Step-3: ELSE add newFeature to the featureList array`
   - Add new feature using **Slider**
     - `Step-1: IF newFeature already exists in the featureList array?`
     - `Step-2: IF exists THEN update the value of that particular feature`
     - `Step-3: Remove older feature from featureList array`
     - `Step-4: ELSE add newFeature to the featureList array`
* Number-2 feature Implementation
   - Sending Email to user's email
     - `Step-1: Store user form data to component level state`
     - `Step-2: Call sendEmail action with user form data`
     - I will talk about this more later on the Backend section

### Managing state in this application
So, as I said I have used context API for managing state. All my context-related files are located in `/brainekt-assignment/task-1/client/src/context`<br>

**Context folder structure** `/client/context`
 - costContext -> I'm going to use this context for managing cost state so name it costContext
   - costContext.js -> In this file I initialize the context
   - costReducer.js -> All the state manipulation logic goes here. Like in which action call which state it should change.
   - costState.js -> All the actions method is located in this file. Those methods will dispatch an action to the reducer with data that need to be changed
 - types.js -> Actions/Dispatch types goes here. When an action is fired reducer will look for which type of action is this to decide which state should be changed

### Components
All my components files are located in `/brainekt-assignment/task-1/client/src/components`<br>
**Context folder structure** `../client/components`
 - components
   - Common -> Reusable components go here. We can use those reusable components to minimize, clean, and remove duplicates in our code. It also helps us to maintain the DRY (Don't Repeat Yourself) principle.
     - CardLayout.js
     - NumberSlider.js
     - SliderComp.js
     - CheckBox.js
   - FeatureList -> Features components are located here, like Basic-feature, common-feature, login-system, payment, etc.
   - Layout -> Layout component is like AppNavBar, Footer, Header, Dashboard, etc all those types of the file located in this folder
     - AppNavBar.js -> I just only have one in this case
   - Cost.js -> The cost component is the right side section of this app, where you can see your selected website feature name, cost, and total cost of your chosen feature-list
   - UserForm.js -> It's a simple user form that has (name, email, phone) to send email to the user and save those data<br>

**All components insert method title and values comes from `/task-1/client/src/featuersData.json` file**

## Server/backend Description:
We need this server for sending email and storing user data
* Library/Package list
   1. ExpressJS -> For creating a server that can accept the HTTP request and send response
   2. Nodemailer -> Sending email
   3. Mongoose -> For interacting with MongoDB database and define the schema
   4. Nodemon -> Continuously watching our server files for restarting the server on file changes
   5. Concurrently -> Run both client/frontend and server/backend at the same time without extra command and terminal for front and backend

### Environment variables
**I already put the necessary environment variable in this project**
* We need the following environment variable listed below
```
PORT=5000
NODE_ENV=
MONGO_URI = 

// Node Mailer
SMTP_HOST=
SMTP_EMAIL=
SMTP_PASSWORD=
FROM_EMAIL=
FROM_NAME=
```

### Server folder Structure
`/brainekt-assignment/task-1`
- client -> All the client-side code are in this folder
- config -> Configuration files for this server are in this folder
  - config.env -> this files holds all the environment variables
  - db.json -> Database connection and configuration like connection string.
- controllers
  - emailSenderController.js -> This controller is responsible for sending email
- models
  - UserModel.js -> User Data model
- routes
  - emailSenderRoutes.js -> Email sending routes defination
- utils -> Utility function goes in here, so this function can be import anywhere in this project and can be used
  - sendEmail.js -> Utility function for sending email
- package-lock.json
- package.json -> Package list and npm script
- README.md -> Details instruction on how to install and this project
- server.js -> Main server file

**That's all, Thank you for reading**