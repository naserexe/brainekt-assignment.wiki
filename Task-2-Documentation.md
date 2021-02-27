# Welcome to the Task-1 Documentation

## Purpose of this project:
This is a simple Dashboard based on SHODAN REST API that shows some network or internet-related information and functionality Like

* Your IP information
* Request header
* Your [Shodan](https://developer.shodan.io/api) API status
* You can Resolve DNS
* And also Reverse DNS

## Used Technology
* React
* Redux

## Description:

* Library/Package list
  1. React.js -> Building the app
  2. Redux -> For managing global state
  3. Axios -> For sending XMLHttpRequest (XHR)
  4. Material-UI -> styled-components for designing UI

### Functionality Implementation
This application just send some HTTP request on SHODAN REST API and get some data and render it to frontend
* Sending request, getting data, and rendering methodology / Managing state
   - When the dashboard loads every other component that is passed into the dashboard also load.
   - Every component has a `useEffect` hook that will run all the functions inside this hook when the component load and also it can trigger re-render based on the variable we put into the `useEffect` dependency array, if the variable value changes.
   - Inside of that `useEffect` I call the respective redux action method
   - Then that redux action will call an API function and then the API function sends an XHR/ HTTP request on the server. After that, it will return the response data to the redux action where it called from.
   - Finally, action will be dispatch with action-type and data that needs to be changed or add to the respective reducer. Then the new data will be shown on those components using these reducer states.

## Directory structure
`/brainekt-assignment/task-2`
- public
- src
  - API
    - axiosConfig.js
    - ipInfoAPI.js
    - utilityAPI
  - components
    - common
      - ProgressBarCircle.js
      - Title.js
    - Dashboard
      - Dashboard.js
      - ListItems.js
    - APIStatus.js
    - DNSResolve.js
    - DNSReverse.js
    - HeaderInfo.js
    - IpInfo.js
  - redux
    - actions
      - ipAction.js
      - utilityAction.js
    - reducers
      - index.js
      - ipInfoReducer.js
      - utilityReducer.js
    - store.js
    - types.js
  - App.css
  - App.js
  - index.js
  - .env
  - package-lock.json
  - package.json
  - README.md 

### Components
All my components files are located in `/brainekt-assignment/task-1/client/src/components`<br>
**Context directory structure** `../client/components`
 - components
   - Common -> Reusable components go here. We can use those reusable components to minimize, clean, and remove duplicates in our code. It also helps us to maintain the DRY (Don't Repeat Yourself) principle.
     - CardLayout.js
     - NumberSlider.js
     - SliderComp.js
     - CheckBox.js
   - FeatureList -> Features components are located here, like Basic-feature, common-feature, login-system, payment, etc.
   - Layout -> Layout component is like AppNavBar, Footer, Header, Dashboard, etc all those types of the file located in this directory
     - AppNavBar.js -> I just only have one in this case
   - Cost.js -> The cost component is the right side section of this app, where you can see your selected website feature name, cost, and total cost of your chosen feature-list
   - UserForm.js -> It's a simple user form that has (name, email, phone) to send email to the user and save those data

## Server/backend Description:
We need this server for sending email and storing user data
* Library/Package list
   1. ExpressJS -> For creating a server that can accept the HTTP request and send a response
   2. Nodemailer -> Sending email
   3. Mongoose -> For interacting with MongoDB database and define the schema
   4. Nodemon -> Continuously watching our server files for restarting the server on file changes
   5. Concurrently -> Run both client/frontend and server/backend at the same time without extra command and terminal for front and backend

### Environment variables
**I already put the necessary environment variable in this project**
* We need the following environment variable listed below
```
REACT_APP_API_KEY=
```

### Server directory Structure
`/brainekt-assignment/task-1`
- client -> All the client-side code are in this directory
- config -> Configuration files for this server are in this directory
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