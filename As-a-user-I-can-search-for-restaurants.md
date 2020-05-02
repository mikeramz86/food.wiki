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

##Installing Axios
1. `npm install axios`

##Creating GET and basic API set up
1. Create new folder called **api**
2. Create new file 
3. follow api file boiler plate
