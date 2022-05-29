# About
`VegtexComponent` is the class that used to define your custom components(HTML tags).
Specification: `new VegtexComponent (tag, componentConfig)`

# Example
Example of defining `<my-component>` tag:
```js
// components/my-component.js
import vegtex from 'vegtex'

export default new vegtex.VegtexComponent('my-component', {
    // state(), template(), style(), events, props
})
```
```html
<my-component></my-component>
```

# Templating
Template - is the HTML that will be placed inside the component instance. To define HTML template, define the `template()` method:
```js
// components/my-component.js
import vegtex from 'vegtex'

export default new vegtex.VegtexComponent('my-component', {
    template() {
        return /*html*/`
            <p>Hello world</p>
        `
    }
})
```
```html
<my-component></my-component>
```

# Styling

# State

# Events

# Properties

Wiki page in progress.