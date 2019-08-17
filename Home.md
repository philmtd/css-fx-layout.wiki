# css-fx-layout

## API Overview

### HTML data-attributes

| Attribute | API | Values |
| --- |---| --- |
| `data-layout` | `<direction>` `[reverse]` `[wrap]` | `row \| column` |
| `data-layout-align` | `<main-axis>` `<cross-axis>` | main-axis: `start \| end \| center \| space-between \| space-around \| space-evenly`; cross-axis: `start \| end \| center \| baseline \| stretch` |
| `data-layout-gap` | `<gap in px, em, rem>` (customisable through SCSS mixin) | `1unit` - `24unit` (replace unit with `px`, `em` or `rem`) |

### CSS classes
See <this page> to get an overview of all possible CSS classes.