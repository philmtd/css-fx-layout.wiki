# css-fx-layout

## API Overview

### Layout
| Attribute | API | Values |
| --- |---| --- |
| `data-layout` | `<direction>` `[reverse]` `[wrap]` | `row \| column` |
| `data-layout-align` | `<main-axis>` `<cross-axis>` | main-axis: `start \| end \| center \| space-between \| space-around \| space-evenly`; cross-axis: `start \| end \| center \| baseline \| stretch` |

### Layout Gap
| Attribute | API | Values |
| --- |---| --- |
| `data-layout-gap` | `<gap in px, em, rem>` (customisable through SCSS mixin) | `1unit` - `24unit` (replace unit with `px`, `em` or `rem`) |

To use layout-gap you need to `@import "~css-fx-layout/src/layout-gap;"`!

Alternatively you can the mixins: `@import "~css-fx-layout/src/lib/mixins";` and then you can define your own layout-gap classes easily. This will reduce unnecessary CSS code in your project. To do this include the following mixin at the root of the SCSS:

```scss
// Default 1-24 and px, em and rem
@include fxLayoutGap();

// Customize:
// This will create the classes/data-selectors from 1-12 and only for px and em values
@include fxLayoutGap(1, 12, px em)
```

### Show/Hide and media queries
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
@import "~css-fx-layout/src/lib/mixins";
// This will make the div blue on phones
div {
    background-color: red;
    @include phone {
        background-color: blue;
    }
}
```