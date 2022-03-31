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