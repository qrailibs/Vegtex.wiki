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

# State

# Events

# Properties

Wiki page in progress.