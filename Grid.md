Grid is an infinitely nestable 12 column layout container. By default it has no margins or paddings but they can be added as needed using the `margin` or `padding` parameters. The columns defined are always relative to the container, not the parent element.

Note that while `<Grid/>` is a considered a core component, it's actually derived from [`<Base />`](https://github.com/obartra/reflex/wiki/Base)

## API

All parameters are optional

| Parameter     | Type                    | Valid Values             | Default   |
|---------------|-------------------------|--------------------------|-----------|
| align         | String                  | top / center / bottom    | stretch   |
| justify       | String                  | left / center / right    | left      |
| margin        | Array / String / Number | 0 / 0.5 / 1 / 2          | [0]       |
| padding       | Array / String / Number | 0 / 0.5 / 1 / 2          | [0]       |
| size          | Number / String         | [1, 12] / fit / auto     | 12        |
| paddingTop    | Number                  | 0 / 0.5 / 1 / 2          | undefined |
| paddingRight  | Number                  | 0 / 0.5 / 1 / 2          | undefined |
| paddingBottom | Number                  | 0 / 0.5 / 1 / 2          | undefined |
| paddingLeft   | Number                  | 0 / 0.5 / 1 / 2          | undefined |
| marginTop     | Number                  | 0 / 0.5 / 1 / 2          | undefined |
| marginRight   | Number                  | 0 / 0.5 / 1 / 2          | undefined |
| marginBottom  | Number                  | 0 / 0.5 / 1 / 2          | undefined |
| marginLeft    | Number                  | 0 / 0.5 / 1 / 2          | undefined |

### Align

Vertically aligns the contents of the `Grid`:

[<img src="https://github.com/obartra/reflex/blob/master/img/align.png" width="300" />](https://obartra.github.io/reflex/?selectedKind=%20Grid&selectedStory=Align)

### Justify

Horizontally aligns the contents of the `Grid`

[<img src="https://github.com/obartra/reflex/blob/master/img/justify.png" width="300" />](https://obartra.github.io/reflex/?selectedKind=%20Grid&selectedStory=Justify)

### Spacing

There are 2 ways to define separation between Grids, `padding` and `margin`. They are both defined following css syntax as explained [here](https://github.com/obartra/reflex/wiki/Spacing).

#### Margin

It's a shorthand for setting `marginTop`, `marginRight`, `marginBottom` and `marginLeft` individually. Values set represent multiples or fractions of gutter size (`24px`). E.g. `margin={1}` is equivalent to `margin: 24px` in css. Similarly, `margin="1 0"` will set vertical margin to `24px` and horizontal one to `0`. Check the [formats section](https://github.com/obartra/reflex/wiki/Spacing#formats) to see the different valid values.

#### Padding

It's a shorthand for setting `paddingTop`, `paddingRight`, `paddingBottom` and `paddingLeft` individually. Values set represent multiples or fractions of gutter size (`24px`). E.g. `padding={1}` is equivalent to `padding: 24px` in css. Similarly, `padding="1 0"` will set vertical pading to `24px` and horizontal one to `0`. Check the [formats section](https://github.com/obartra/reflex/wiki/Spacing#formats) to see the different valid values.

#### margin[Direction] / padding[Direction]

A number indicating if half, full, double or no margin / padding (0.5, 1, 2, 0, respectively) should be applied on that direction.

### Size

This parameter indicates the number of columns to size this component. The value can range from `1` through `12` (inclusive).

There are 2 additional sizing options that cause an element to break its normal flow within the grid:

- `fit`: To size to fit the content (regardless of columns)
- `auto`: To evenly divide the remaining space with other elements.

You can see usage examples of `'fit'` on the tab navigation on the [report page](https://obartra.github.io/reflex/?selectedKind=%20Examples&selectedStory=Report) example.

## Page Margins

This layout system has 48px page margins. This means that the top level Grid will have these margins. For convenience, we've created a `<Root>` component that does just that.

For instance, the following 2 examples are equivalent:

```jsx
import { Root, Grid } from 'xn-reflex'

// with Root
<Root>
  <Grid />
  {/* ... */}
</Root>

// without Root
<Grid margin={[0, 1.5]} />
  <Grid />
  {/* ... */}
</Grid>
```
