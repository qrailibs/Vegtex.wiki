`vegtex.createRouter(routes, options)` function allows to create simple routing.

# Creating router
Example:

```html
<router-view></router-view>

<router-link to="index">Страница входа</router-link>
<router-link to="register">Страница регистрации</router-link>
```
```js
// Pages
import login from './views/login'
import register from './views/register'
import _404 from './views/404'

// App
const routes = {
    'index': login,
    'register': register,
    '404': _404
}
vegtex.createRouter(routes)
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
