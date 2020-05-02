## Expo CLI Libraries
* [Icons Listing: Expo Library](https://github.com/expo/vector-icons)
  * [Icon Library](https://expo.github.io/vector-icons/)


## Adding icons
1. `import {name of icon library} from '@expo/vector-icons'`
2. `<name of icon library name="name of icon" size={} />`


## Managing State
1. Have some piece of state `searchTerm` inside the Parent SearchScreen
2. That state will be modified and changed in the SearchBar
3. We pass a **CallBack** from the Parent to the Child so it can change that piece of state
4. We will also pass down the specific state down `searchTerm` as a value prop inside the `TextInput`

## Installing Axios
1. `npm install axios`

## Creating GET and basic API set up
1. Create new folder called **api**
2. Create new file 
3. follow api file boiler plate

## API request
1. create new state [results, setResults] = useState([])
2. instead of writing code in you submit you can write a helper function to do that

`const searchApi = {} => {`
 `yelp.get('/search')`
`}`
3. whenever you make a network request it's an async operation. you can use the async function
4. wait for some response to get back once that thing resolves with some sort of data we will asign the result to the response variable.
5. the response variable will have some data from it (.data property) 
6. use setter to switch state

## Create an error messages
1. wrap helper function with `try {} catch(err) {}}`
2. then you'll have to create a state in order to show it on screen `const [errorMessage, setErrorMessage] = useState('')`
3. then inside catch you set the new state inside it `catch(error) {setErrorMessage()}`
4. add new `<Text>{errorMessage}</Text>`
5. use ternary expression for conditional render: `{errorMessage ? <Text> {errorMessage}</Text> : null}`

## Repetive calls when you set a call inside the component
### Flow in SearchScreenComponent
1. SearchScreen function is called
2. searchAPI called immediately
3. Make request to API
4. Get serach results, call setter
5. Updated state causes the component to rerender

**Any time we call the setter function the function will get called again!!**
**ANy time we want to do some initial state change inside our compoenent we will never call a function directly inside the component because we might easily be put inside an infinite loop**

