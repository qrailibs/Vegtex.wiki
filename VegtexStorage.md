`VegtexStorage` is the class that allows to create state management storage. 

# State
Example of creating empty storage:
```js
import vegtex from 'vegtex'

const global = new vegtex.VegtexStorage()
```

# Actions

# Mutations

# Events

# API Reference
## Options
`state` - current state
```js
const global = new vegtex.VegtexStorage({
    // Initial state variables & values
    state: { 
        x: 0 
    } 
})
console.log(global.state.x) // 0
```
***
`actions` - storage actions
```js
const global = new vegtex.VegtexStorage({
    actions: { 
        someAction() { }
    } 
})
```
***
`mutations` - storage mutations
```js
const global = new vegtex.VegtexStorage({
    mutations: { 
        someMutation() { }
    } 
})
```
***
`events` - storage events

## Methods
`createAction(name)` - create new action in storage:
```js
const global = new vegtex.VegtexStorage()
global.createAction('someAction', () => {})
```
***
`dispatch(name)` - dispatch action:
```js
const global = new vegtex.VegtexStorage()
global.createAction('someAction', () => {})
global.dispatch('someAction')
```
***
`createMutation(name)` - create new mutation in storage:
```js
const global = new vegtex.VegtexStorage()
global.createMutation('someMutation', () => {})
```
***
`commit(name)` - commit mutation:
```js
const global = new vegtex.VegtexStorage()
global.createMutation('someMutation', () => {})
global.commit('someMutation')
```
***
`createEvent(name)` - create new event in storage:
```js
const global = new vegtex.VegtexStorage()
global.createEvent('someEvent')
```
***
`subscribe(eventName, handler)` - subscribe to the event:
```js
const global = new vegtex.VegtexStorage()
global.createEvent('someEvent')
global.subscribe('someEvent', () => console.log('someEvent fired'))
```
***
`emit(eventName)` - emit the event(calls all it's handlers):
```js
const global = new vegtex.VegtexStorage()
global.createEvent('someEvent')
global.subscribe('someEvent', () => console.log('someEvent fired'))
global.emit('someEvent') // someEvent fired
```