`VegtexStyle` is the class that allows to create styling without writing any CSS

# Creating style
Example of creating simple style with also hover styling:
```js
// Text color is black, but when element is under cursor, text color is grey
const style = new vegtex.VegtexStyle((Style) => ({
    ':host': [ Style.TextColor.rgb(0, 0, 0) ],
    ':hover': [ Style.TextColor.rgb(60, 60, 60) ]

    // 'STATE OR SELECTOR': [ /* Style PROPS */ ]
}))
```
# Using style
## Getting CSS
After creating the style you can get it's CSS to paste in some `<style>`:
```js
const style = new vegtex.VegtexStyle((Style) => ({
    ':host': [ Style.TextColor.rgb(0, 0, 0) ],
    ':hover': [ Style.TextColor.rgb(60, 60, 60) ]
)})

console.log(style.css('my-component')) 
// my-component { color: rgb(0, 0, 0); } 
// my-component:hover { color: rgb(60, 60, 60); }
```

## Getting inline CSS
Or also you can get inline CSS to use it in your HTML:
```js
const style = new vegtex.VegtexStyle((Style) => ({
    ':host': [ Style.TextColor.rgb(0, 0, 0) ]
)})

console.log(`<p style="${style}">Hi</p>`) // <p style="color: rgb(0, 0, 0);">Hi</p>
```
**Note**: when you get inline CSS, you getting only the `:host` state props exported, as inline css doesn't allows to use pseudo-classes.

## Using to style component childs
The main thing for which `VegtexStyle` is used is to style the component childs. There is two ways to do it:

### 1. Styling inline
The first way to style component childs is by creating a separated style for each styled element and using it inline. 
Example:
```js
import vegtex from 'vegtex'

const titleStyle = new vegtex.VegtexStyle((Style) => ({
    ':host': [
        Style.TextColor.rgba(0, 0, 0, 1),
        Style.Margin.Bottom.px(15)
    ]
}))
const textStyle = new vegtex.VegtexStyle((Style) => ({
    ':host': [
        Style.TextColor.rgba(0, 0, 0, 0.6)
    ]
}))

new vegtex.VegtexComponent('my-component', {
    template() {
        return `
            <h1 style="${titleStyle}">Some title</h1>
            <p style="${textStyle}">Some text here</p>
        `
    }
})
```

### 2. Styling by states
The second way to style child comppnents is styling by using CSS selectors inside states. Example:
```js
import vegtex from 'vegtex'

new vegtex.VegtexComponent('my-component', {
    template() {
        return `
            <h1>Title</h1>
            <p>And some text</p>
        `
    },
    style: (Style) => ({
        ' > h1': [
            Style.TextColor.rgba(0, 0, 0, 1),
            Style.Margin.Bottom.px(15)
        ]
        ' > p': [
            Style.TextColor.rgba(0, 0, 0, 0.6)
        ]
    })
})
```

# Style states
When creating style, firstly you define states and after properties of each style. The base state of style is `:host`.
Also any other CSS states can be defined.
Known states:
- `:hover` - when element is under cursor
- `:focus`, `:focus-visible`, `:focus-within` - when element is in focus

> But also you can specify any existing CSS selector/pseudo-selector

# Style properties
Style properties is used to describe style of some state. Style properties passed to VegtexStyle callback as `Style` argument.
All available style properties:
- **Style.Width** - width
    - `Style.Width.px(number)`
    - `Style.Width.rem(number)`
    - `Style.Width.em(number)`
    - `Style.Width.vw(number)`
    - `Style.Width.vh(number)`
    - `Style.Width.percent(number)`
    - `Style.Width.fill`
- **Style.MinWidth** - minimum allowed width
    - `Style.MinWidth.px(number)`
    - `Style.MinWidth.rem(number)`
    - `Style.MinWidth.em(number)`
    - `Style.MinWidth.vw(number)`
    - `Style.MinWidth.vh(number)`
    - `Style.MinWidth.percent(number)`
    - `Style.MinWidth.fill`
- **Style.MaxWidth** - maximum allowed width
    - `Style.MaxWidth.px(number)`
    - `Style.MaxWidth.rem(number)`
    - `Style.MaxWidth.em(number)`
    - `Style.MaxWidth.vw(number)`
    - `Style.MaxWidth.vh(number)`
    - `Style.MaxWidth.percent(number)`
    - `Style.MaxWidth.fill`
- **Style.Height** - height
    - `Style.Height.px(number)`
    - `Style.Height.rem(number)`
    - `Style.Height.em(number)`
    - `Style.Height.vw(number)`
    - `Style.Height.vh(number)`
    - `Style.Height.percent(number)`
    - `Style.Height.fill`
- **Style.MinHeight** - minimum allowed height
    - `Style.MinHeight.px(number)`
    - `Style.MinHeight.rem(number)`
    - `Style.MinHeight.em(number)`
    - `Style.MinHeight.vw(number)`
    - `Style.MinHeight.vh(number)`
    - `Style.MinHeight.percent(number)`
    - `Style.MinHeight.fill`
- **Style.MaxHeight** - maximum allowed height
    - `Style.MaxHeight.px(number)`
    - `Style.MaxHeight.rem(number)`
    - `Style.MaxHeight.em(number)`
    - `Style.MaxHeight.vw(number)`
    - `Style.MaxHeight.vh(number)`
    - `Style.MaxHeight.percent(number)`
    - `Style.MaxHeight.fill`
- `Style.Fill` - fill parent (*width: 100%; height: 100%*)
- `Style.Fullscreen` - make element of screen size (*width: 100vw; height: 100vh*)
- **Style.Margin** - spacing
    - **Style.Margin.Top**
        - `Style.Margin.Top.px(number)`
        - `Style.Margin.Top.rem(number)`
        - `Style.Margin.Top.em(number)`
        - `Style.Margin.Top.vw(number)`
        - `Style.Margin.Top.vh(number)`
        - `Style.Margin.Top.percent(number)`
        - `Style.Margin.Top.fill`
    - **Style.Margin.Bottom**
        - `Style.Margin.Bottom.px(number)`
        - `Style.Margin.Bottom.rem(number)`
        - `Style.Margin.Bottom.em(number)`
        - `Style.Margin.Bottom.vw(number)`
        - `Style.Margin.Bottom.vh(number)`
        - `Style.Margin.Bottom.percent(number)`
        - `Style.Margin.Bottom.fill`
    - **Style.Margin.Left**
        - `Style.Margin.Left.px(number)`
        - `Style.Margin.Left.rem(number)`
        - `Style.Margin.Left.em(number)`
        - `Style.Margin.Left.vw(number)`
        - `Style.Margin.Left.vh(number)`
        - `Style.Margin.Left.percent(number)`
        - `Style.Margin.Left.fill`
    - **Style.Margin.Right**
        - `Style.Margin.Right.px(number)`
        - `Style.Margin.Right.rem(number)`
        - `Style.Margin.Right.em(number)`
        - `Style.Margin.Right.vw(number)`
        - `Style.Margin.Right.vh(number)`
        - `Style.Margin.Right.percent(number)`
        - `Style.Margin.Right.fill`
    - **Style.Margin.All**
        - `Style.Margin.All.px(number)`
        - `Style.Margin.All.rem(number)`
        - `Style.Margin.All.em(number)`
        - `Style.Margin.All.vw(number)`
        - `Style.Margin.All.vh(number)`
        - `Style.Margin.All.percent(number)`
        - `Style.Margin.All.fill`
- **Style.Padding** - inner spacing
    - **Style.Padding.Top**
        - `Style.Padding.Top.px(number)`
        - `Style.Padding.Top.rem(number)`
        - `Style.Padding.Top.em(number)`
        - `Style.Padding.Top.vw(number)`
        - `Style.Padding.Top.vh(number)`
        - `Style.Padding.Top.percent(number)`
        - `Style.Padding.Top.fill`
    - **Style.Padding.Bottom**
        - `Style.Padding.Bottom.px(number)`
        - `Style.Padding.Bottom.rem(number)`
        - `Style.Padding.Bottom.em(number)`
        - `Style.Padding.Bottom.vw(number)`
        - `Style.Padding.Bottom.vh(number)`
        - `Style.Padding.Bottom.percent(number)`
        - `Style.Padding.Bottom.fill`
    - **Style.Padding.Left**
        - `Style.Padding.Left.px(number)`
        - `Style.Padding.Left.rem(number)`
        - `Style.Padding.Left.em(number)`
        - `Style.Padding.Left.vw(number)`
        - `Style.Padding.Left.vh(number)`
        - `Style.Padding.Left.percent(number)`
        - `Style.Padding.Left.fill`
    - **Style.Padding.Right**
        - `Style.Padding.Right.px(number)`
        - `Style.Padding.Right.rem(number)`
        - `Style.Padding.Right.em(number)`
        - `Style.Padding.Right.vw(number)`
        - `Style.Padding.Right.vh(number)`
        - `Style.Padding.Right.percent(number)`
        - `Style.Padding.Right.fill`
    - **Style.Padding.All**
        - `Style.Padding.All.px(number)`
        - `Style.Padding.All.rem(number)`
        - `Style.Padding.All.em(number)`
        - `Style.Padding.All.vw(number)`
        - `Style.Padding.All.vh(number)`
        - `Style.Padding.All.percent(number)`
        - `Style.Padding.All.fill`
- `Style.AutoContent` - apply auto-flow to the content (*display: flex*)
- `Style.Custom(cssProp, cssValue)` - apply custom css property and value 
- `Style.Force(styleProp)` - force property to be applied as important