# CSS from W3Schools.com

## Topics to cover

-   `background-position` Property.
-   [All CSS Background Properties](https://www.w3schools.com/css/css_background_shorthand.asp)
-

## Horizontal Center Div.

Any div can be horizontally centered by setting the `margin-left` and `margin-right` properties to `auto`.

```css
.target {
    margin-left: auto;
    margin-right: auto;
}
```

_However, the div must have smaller `width` to observe changes. Otherwise, it'd behave like any other **BLOCK** element (with 100% width)._

## Padding and Element Width

Here, the `<div>` element is given a width of 300px. However, the actual width of the `<div>` element will be 350px (300px + 25px of left padding + 25px of right padding):

```css
div {
    width: 300px;
    padding: 25px;
}
```
