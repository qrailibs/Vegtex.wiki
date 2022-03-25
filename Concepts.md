Intuitive styling:
import { VegtexComponent } from 'vegtex'

```js
new VegtexComponent('', {
    style(Style) => [
        Style.TextColor.Color1,
        Style.BgColor.Color10,

        Style.Border.Basic,
        Style.Rounding.px(15),

        Style.UserSelect.None,
        Style.PointerEvents.None
    ]
})
```