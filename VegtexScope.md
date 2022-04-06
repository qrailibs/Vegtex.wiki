# Creating scope
`VegtexScope` is the class that can be used to create scopes to handle elements and it's events.
Scopes feature usually used to make forms and other reactive interfaces.
Example:
```html
<!-- Inside that element refs and events will be handled -->
<div @scope="my-scope"></div>
```
```js
import vegtex from "vegtex"

// Handle the element with attribute @scope="my-scope"
new vegtex.VegtexScope('my-scope')
```

# References
References allows to access particular elements inside scope element in scope methods.
To define reference in HTML you have to specify `@ref` attribute with name of reference.
In JS you have to define property with object as value and a property `ref` with value of `@ref` that you want to reference.
Example:
```html
<div @scope="my-scope">
    <p @ref="myRefValue">Hello!</p>
</div>
```
```js
new vegtex.VegtexScope('my-scope', {
    myRef: { ref: 'myRefValue' }
})
```

# Events and Methods
Inside scope you can create a methods that can be be also event handlers.
Inside methods you can also access references and variables.
Example of defining method and accessing reference:
```html
<div @scope="my-scope">
    <p @ref="myRefValue">Hello!</p>
</div>
```
```js
new vegtex.VegtexScope('my-scope', {
    myVar: 1000,
    myRef: { ref: myRefValue },

    myMethod() {
         console.log(this.myVar) // 1000
         console.log(this.myRef.innerText) // Hello!
    } 
})
```

***

To handle events inside scope you just use `@` and the event name, as value you have to enter name of method, that will be event handler:
```html
<div @scope="my-scope">
    <button @click="myOnClick">Scope button!</button>
</div>
```
```js
new vegtex.VegtexScope('my-scope', {
    myOnClick(event) {
        console.log('Clicked button!')
    } 
})
```

# Binding
You can use **binding** to bind fields to the scope variables. Example:
```html
<div @scope="my-scope">
    <input @bind="name">
    <input @bind="pass">
    <button @click="printData">Show data in console!</button>
</div>
```
```js
new vegtex.VegtexScope('my-scope', {
    name: null,
    pass: null,

    printData() {
        console.log(this.name, this.pass)
    } 
})
```

# Templating
Documentation soon.