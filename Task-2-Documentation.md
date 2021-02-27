# Welcome to the Task-2 Documentation

## Purpose of this project:
This is a simple Dashboard based on SHODAN REST API that shows some network or internet-related information and functionalities like below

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
   - Every component has a `useEffect` hook that will run all the functions inside this hook when the component load and also it can trigger a re-render based on the variable we put into the `useEffect` dependency array, if the variable value changes.
   - Inside of that `useEffect` I call the respective redux action method
   - Then that redux action will call an API function and then the API function sends an XHR/ HTTP request on the server. After that, it will return the response data to the redux action where it is called from.
   - Finally, action will be dispatch with action-type and data that needs to be changed or add to the respective reducer. Then the new data will be shown on those components using these reducer states.

### Redux directory structure
`/brainekt-assignment/task-2/src/redux`
  - redux
    - actions -> Actions file go here
      - ipAction.js -> Indivisual action file for specific feature
      - utilityAction.js
    - reducers -> Reducer file go into this directory
      - index.js -> All the reducer file is exported from this index file
      - ipInfoReducer.js
      - utilityReducer.js
    - store.js -> Main redux store that's hold the full global application state
    - types.js -> Action types that are going to be dispatch

### Components
All my components files are located in `/brainekt-assignment/task-2/client/src/components`<br>
**Context directory structure** `../src/components`
 - components
   - Common -> Reusable components go here. We can use those reusable components to minimize, clean, and remove duplicates in our code. It also helps us to maintain the DRY (Don't Repeat Yourself) principle.
     - ProgressBarCircle.js
     - Title.js
   - Dashboard-> Dashboard related file go into this directory
   - APIStatus.js -> This will render API status
   - DNSResolver.js -> It has a text filed, button, and typography. If you put a hostname and click resolve it will show you the IP of that hostname
   - DNSReverse.js -> Oposites of DNSResolver
   - HeaderInfo.js -> Shows details about response header
   - IPInfo.js -> Shows your IP details

**That's all, Thank you for reading**