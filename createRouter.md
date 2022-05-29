`vegtex.createRouter(routes, options)` function allows to create simple routing.

# Creating router
Example:

```html
<router-view></router-view>

<router-link to="index">Index</router-link>
<router-link to="register">Register</router-link>
```
```js
// main.js

// Pages
import login from './views/login.js'
import register from './views/register.js'

// App
const routes = {
    'index': login,
    'register': register
}
vegtex.createRouter(routes)
```
```js
// login.js
import vegtex from 'vegtex'

export default new vegtex.VegtexComponent(null, {
    template() {
        return `
            <p>Login Page</p>
        `
    }
})
```
```js
// register.js
import vegtex from 'vegtex'

export default new vegtex.VegtexComponent(null, {
    template() {
        return `
            <p>Register Page</p>
        `
    }
})
```

# Modes
When you create a router, you can specify it's mode.
There is only 2 modes:
1. Mode 'spa' (Mode for single-page applications, allows to rerender/switch pages dynamicly)
2. Mode 'multipage' (Mode for non single-page applications, allows to store history)
To specify a mode, you just pass options to `createRouter` with the `mode` option value. Example:
```js
vegtex.createRouter(routes, {
    mode: 'multipage'
})
```
> Note: default mode of router is `spa` mode

# Styling
Also you can style the `<router-view>` and `<router-link>` elements. 
The `viewStyle` and `linkStyle` options is used to define styles. Example:
```js
vegtex.createRouter(routes, {
    viewStyle: (Style) => ({
        ':host': [
            Style.Fullscreen,
            Style.AutoContent,
            Style.Direction.Vertical,
            Style.Align.Center,
            Style.Justify.Center,

            Style.Padding.All.rem(1),
        ]
    }),
    linkStyle: (Style) => ({
        ':host': [
            Style.Force(Style.TextDecoration.None)
        ]
    })
})
```
