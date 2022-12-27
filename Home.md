# Getting started

How to quickly set this library up in your project:

```
npm i -s css-fx-layout
```

Then add the following to your main stylesheet according to your needs:
```scss
@use "css-fx-layout/src/lib/mixins" as fx;
@import "css-fx-layout";

@include fx.fxLayoutGap(1, 8, px em); // customise according to your needs
```

# API Overview

## Layout

### Attributes
| Attribute | API | Values | Example |
| --- |---| --- |---|
| `data-layout` | `<direction>` `[reverse]` `[wrap]` | `row \| column` | `data-layout="row"` |
| `data-layout-align` | `<main-axis>` `<cross-axis>` | main-axis: `start \| end \| center \| space-between \| space-around \| space-evenly`; cross-axis: `start \| end \| center \| baseline \| stretch` | `data-layout-align="start center"` |

### CSS classes
| CSS Class | API | Values | Description |
|---|---|---|---|
| `.fx-layout-*` | replace `*` with a value | `row \| column \| reverse \| wrap` | e.g. `fx-layout-row`. If you want a reversed/wrapped row, you will also need `fx-layout-reverse` or `fx-layout-wrap`. |
| `.fx-align--*-x` | replace `*` with a value | `start \| end \| center \| space-between \| space-around \| space-evenly` | e.g. `fx-align--start-x` |
| `.fx-align--x-*` | replace `*` with a value | `start \| end \| center \| baseline \| stretch` | e.g. `fx-align--x-center` |

### Responsive API
You can append `--desktop`, `--tablet` or `--phone` either to the data-attribute or the CSS class to get a separate layout on one of those screen sizes (see below for a list of the screen sizes). For example you could do this:

```html
<div data-layout="row" data-layout-gap="24px" data-layout--phone="column reverse">
  <div>First</div>
  <div>Second</div>
</div>
```

It will show the divs next to each other with a gap of 24 pixels in a row by default. On phones the divs will be aligned in a column and reversed, so the second div will be shown above the first. Here's the same example using classes:

```html
<div class="fx-layout-row fx-gap--24px fx-layout-column--phone fx-layout-reverse--phone">
  <div>First</div>
  <div>Second</div>
</div>
```

**The responsive API is currently only implemented for `layout` and *not* for `layout-align`.**

## Layout Gap
**Layout-gap is not imported by default because it adds a lot of unnecessary CSS if you don't use it. To use layout-gap you need to `@import "~css-fx-layout/src/layout-gap";`, use the mixin (recommended - see below) or include the separate minified CSS file, depending on how you use this library.**

### Attributes
| Attribute | API | Values |
| --- |---| --- |
| `data-layout-gap` | `<gap in px, em, rem>` (customisable through SCSS mixin) | `1unit` - `24unit` (replace unit with `px`, `em` or `rem`) |

### CSS classes
| CSS Class | API | Values | Description |
|---|---|---|---|
| `.fx-gap--XY` | Replace X with a number and Y with a unit | X: 1-24, Y: `px \| em \| rem` | e.g. `fx-gap--4px`. If you choose to customize the selectors (see below) you may have different units and number ranges. |

### Mixins
| Mixin | Description |
|---|---|
| `layoutGap($amount: 4, $unit: px)` | Equivalent to the `data-layout-gap` attribute. Instead of 4 and px you can use any unit and number you like. |
| `fxLayoutGap($from: 1, $to: 24, $gapUnits: px em rem)` | Generates customized layout-gap selectors in your project. See below. |

You can import these mixins from here: `@import "~css-fx-layout/src/lib/mixins";` and then you can generate your own layout-gap classes easily. This will reduce unnecessary CSS code in your project. To do this include the following mixin at the root of the SCSS:

```scss
// Default 1-24 and px, em and rem
@include fxLayoutGap();

// Customize:
// This will create the classes/data-selectors from 1-12 and only for px and em values
@include fxLayoutGap(1, 12, px em)
```

You can also set the gap between elements manually via SCSS using the `layoutGap` mixin:
```scss
div.my-flex-container {
    @include layoutGap(4, px);
}
```

## Show/Hide and media queries
No value required.

| Attribute | Description |
|---|---|
| `data-hide-phone` | Hides the element on phones |
| `data-show-phone` | Shows the element only on phones | 
| `data-hide-desktop` | Hides the element on desktops |
| `data-show-desktop` | Shows the element only on desktops | 
| `data-hide-tablet` | Hides the element on tablets |
| `data-show-tablet` | Shows the element only on tablets |

This uses the following sizes:

| Name | Screen Size |
|---|---|
| Phone | max-width: 479px |
| Tablet | min-width: 480px and max-width: 839px |
| Desktop | min-width: 840px |

If you import the SCSS mixins (`@import "~css-fx-layout/src/lib/mixins";`) you have access to the following mixins: `phone`, `noPhone`, `tablet`, `desktop` and `noDesktop` which you can use like this:

```scss
// This will make the div blue on phones
div {
    background-color: red;
    @include phone {
        background-color: blue;
    }
}
```