# css-fx-layout

## API Overview

### HTML data-attributes

#### Layout
| Attribute | API | Values |
| --- |---| --- |
| `data-layout` | `<direction>` `[reverse]` `[wrap]` | `row \| column` |
| `data-layout-align` | `<main-axis>` `<cross-axis>` | main-axis: `start \| end \| center \| space-between \| space-around \| space-evenly`; cross-axis: `start \| end \| center \| baseline \| stretch` |
| `data-layout-gap` | `<gap in px, em, rem>` (customisable through SCSS mixin) | `1unit` - `24unit` (replace unit with `px`, `em` or `rem`) |

##### Layout Gap
To use layout-gap you need to `@import "~css-fx-layout/src/layout-gap;"`!

Alternatively you can the mixins: `@import "~css-fx-layout/src/lib/mixins";` and then you can define your own layout-gap classes easily. This will reduce unnecessary CSS code in your project. To do this include the following mixin at the root of the SCSS:

```scss
// Default 1-24 and px, em and rem
@include fxLayoutGap();

// Customize:
// This will create the classes/data-selectors from 1-12 and only for px and em values
@include fxLayoutGap(1, 12, px em)
```

#### Show/Hide
No value required.
| Attribute |
|---|
| `data-hide-phone` |
| `data-show-phone` |
| `data-hide-desktop` |
| `data-show-desktop` |
| `data-hide-tablet` |
| `data-show-tablet` |

### CSS classes
See <this page> to get an overview of all possible CSS classes.