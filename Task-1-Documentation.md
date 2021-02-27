# Welcome to the Task-1 Documentation

## Purpose of this project:
It's a pricing calculator react app that will calculate the total price based on the feature you select on this app. There is a bunch of website feature listed on the app and you can choose them using checkbox and slider. Also, there is a user form in the first section that any user can fill-up submit, After submitting the form an email will be sent to that user and save the user data to the database

## Technology I have used
* React
* Express
* MongoDB

## Client/Frontend Description:
* The client is built with React.js
* ContextAPI for managing state
* Material-UI styled-components for designing UI
### Let's talk about how I manage state in this application
So, as I said I have used context API for managing state. All my context-related files are located in `/brainekt-assignment/task-1/client/src/context`<br>

**Context directory structure** `/client/context`
 - costContext -> I'm going to use this context for managing cost state so name it costContext
   - costContext.js -> In this file I initialize the context
   - costReducer.js -> All the state manipulation logic goes here. Like in which action call which state it should change.
   - costState.js -> All the actions method is located in this file. Those methods will dispatch an action to the reducer with data that need to be changed
 - types.js -> Actions/Dispatch types goes here. When an action is fired reducer will look for which type of action is this to decide which state should be changed

### Components
All my components files are located in `/client/src/components`