# VegtexStyle
`VegtexStyle` is the class that allows to create styling without writing any CSS

## Creating style
Example of creating

## Style states
When creating style, firstly you define states and after properties of each style. The base state of style is `:host`.
Also any other CSS states can be defined, for example:
- `:hover` - state when element is under cursor
- `:focus`, `:focus-visible`, `:focus-within` - state when element is in focus
Example:
```js
// Text color is black, but when element is under cursor, text color is grey
new vegtex.VegtexStyle((Style) => ({
    ':host': [ Style.TextColor.rgb(0, 0, 0) ],
    ':hover': [ Style.TextColor.rgb(60, 60, 60) ]
)})
```

## Style properties
Style properties is used to describe style of some state. Style properties passed to VegtexStyle callback as `Style` argument.
All available style properties:
- `Style.Width` - width
    - `Style.Width.px(number)`
    - `Style.Width.rem(number)`
    - `Style.Width.em(number)`
    - `Style.Width.vw(number)`
    - `Style.Width.vh(number)`
    - `Style.Width.percent(number)`
    - `Style.Width.fill`
- `Style.MinWidth` - minimum allowed width
    - `Style.MinWidth.px(number)`
    - `Style.MinWidth.rem(number)`
    - `Style.MinWidth.em(number)`
    - `Style.MinWidth.vw(number)`
    - `Style.MinWidth.vh(number)`
    - `Style.MinWidth.percent(number)`
    - `Style.MinWidth.fill`
- `Style.MaxWidth` - maximum allowed width
    - `Style.MaxWidth.px(number)`
    - `Style.MaxWidth.rem(number)`
    - `Style.MaxWidth.em(number)`
    - `Style.MaxWidth.vw(number)`
    - `Style.MaxWidth.vh(number)`
    - `Style.MaxWidth.percent(number)`
    - `Style.MaxWidth.fill`
- `Style.Height` - height
    - `Style.Height.px(number)`
    - `Style.Height.rem(number)`
    - `Style.Height.em(number)`
    - `Style.Height.vw(number)`
    - `Style.Height.vh(number)`
    - `Style.Height.percent(number)`
    - `Style.Height.fill`
- `Style.AutoContent` - apply auto-flow to the content (*display: flex*)
- `Style.Custom(cssProp, cssValue)` - apply custom css property and value 