`<Layout />` Component allows positioning of stackable, full width, page sections. Code is available [here](https://github.com/obartra/reflex/blob/master/src/layout.hoc.js).

It divides the page in sections like header, body and footer sections. The different stories within the "Layout" section of the [storybook demo](https://obartra.github.io/reflex/?selectedKind=%20Layout) showcase its usage.

## API

All parameters are optional

| Parameter     | Type                    | Valid Values                   | Default   |
|---------------|-------------------------|--------------------------------|-----------|
| fixed         | String                  | top / bottom / undefined       | undefined |
| margin        | Array / String / Number | 0 / 0.5 / 1 / 2                | [0]       |
| overflow      | String                  | scrollbars / undefined         | undefined |
| height        | String                  | parent / auto / fit            | fit       |
| marginTop     | Number                  | 0 / 0.5 / 1 / 2                | undefined |
| marginRight   | Number                  | 0 / 0.5 / 1 / 2                | undefined |
| marginBottom  | Number                  | 0 / 0.5 / 1 / 2                | undefined |
| marginLeft    | Number                  | 0 / 0.5 / 1 / 2                | undefined |

### Height

Height determines how a `<Layout/>` element grows vertically. There are 3 valid values:

- `parent`
  - Sets height to 100% to work around IE `min-height` issues.
  - Its content can exceed 100%.
  - [Example](https://obartra.github.io/reflex/?selectedKind=%20Layout&selectedStory=Parent)
- `fit` (default)
  - Sizes `<Layout>` to fit its content
  - Behaves like `size="fit"` on `<Grid/>` but for vertical spacing.
  - [Example](https://obartra.github.io/reflex/?selectedKind=%20Layout&selectedStory=Default)
- `auto`
  - Sizes to fill the available space
  - If there are multiple siblings with `height="auto"`, divides vertical space evenly among them.
  - Behaves like `size="auto"` on `<Grid>` but for vertical spacing.
  - [Example](https://obartra.github.io/reflex/?selectedKind=%20Layout&selectedStory=Auto)

### Margin

Margin syntax is defined like in css as explained [here](https://github.com/obartra/reflex/wiki/Spacing).

`margin` parameter allows specifying `marginTop`, `marginRight`, `marginBottom` and `marginLeft` more succinctly. Like for `<Grid>`, values set represent multiples or fractions of gutter size (`24px`). E.g. `margin={1}` is equivalent to `margin: 24px` in css. Similarly, `margin="1 0"` will set vertical margin to `24px` and horizontal one to `0`. Check the [formats section](https://github.com/obartra/reflex/wiki/Spacing#formats) to see the different valid values.

### margin[Direction]

A number indicating if half, full, double or no margin should be applied on that direction.

### Overflow

Layout Elements overflow by default. You can set `overflow="scrollbars"` to sets vertical scrollbars when needed instead.

Note that this behavior is only needed if the `<Layout/>` element has a limited height (`auto` and `parent`).

### Fixed

`fixed` parameter can be set to either `"top"` or `"bottom"`. It forces the `<Layout>` Component to break out of the normal flow of the page and positions it either to the top or bottom of the page.

Note that, because of that, any element behind it may need additional padding to ensure it doesn't get placed behind it. To see an example of this and how to work around it, check the implementation of the body in the [Cards Example](https://obartra.github.io/reflex/?selectedKind=%20Examples&selectedStory=Cards)
