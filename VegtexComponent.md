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
And after page will be loaded and rendered in DOM you will see:
```html
<my-component><p>Hello World</p></my-component>
```

# Styling
Component styling offers easy styling without any CSS. The styling method is called **JSS**. To define component's style just create a `style(Style)` method:
```js
// components/my-component.js
import vegtex from 'vegtex'

export default new vegtex.VegtexComponent('my-component', {
    template() {
        return `<p>Hello world</p>`
    },

    style: (Style) => ({
        // Selectors
        
        // To style the component tag
        ':host' => [
            Style.Margin.All.px(10),
            Style.BgColor.black
        ],

        // To style the <p> inside component
        'p' => [
            Style.TextColor.white
        ]
    })
})
```

> Check the `VegtexStyle` documentation for details, because the `style(Style)` method is equivalent of `new VegtexStyle((Style)=>({}))`.

# Events
Also there's event handling feature: you can serve for these types of events:
- Life-cycle events (`mounted`/`unmounted`/`adopted`/`defined`)
- HTML component events (When component tag event is fired)
- HTML selector-based events (When element inside component event is fired)
To define event handlers just create `events` field with the property of event name/selector.

### Life-cycle events
Like in other frameworks there's a lifecycle events, which allows to do stuff when component instance was added/changed/removed in DOM. List of all life-cycle events:
- `defined` (When component tag was defined)
- `mounted` (When component instance was mounted the DOM)
- `unmounted` (When component instance was UNmounted the DOM)
- `adopted` (When component instance was mounted the DOM)
- `prerender`
- `render`

### Component HTML events

### Selector-based HTML events


# State
State is the type of data structure, where you store and manipulate your component's data, when data is being changed - your component is being rerendered.
Example of component with state (`<my-counter>`)
```js
// components/my-counter.js
import vegtex from 'vegtex'

export default new vegtex.VegtexComponent('my-counter', {
    state() {
        // Initial state values
        return {
            counter: 0
        }
    },
    template() {
        return /*html*/`
            <p>Clicked ${this.state.counter} times</p>
        `
    },
    events: {
        click() {
            this.state.counter++
        }
    }
})
```
```html
<my-counter></my-counter>
```
And after page will be loaded and rendered in DOM you will see:
```html
<my-counter><p>Clicked 0 times</p></my-counter>
```
After click you see:
```html
<my-counter><p>Clicked 1 times</p></my-counter>
```

# Properties

Wiki page in progress.