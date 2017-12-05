Grid is an infinitely nestable 12 column layout container. By default it has no margins or paddings but they can be added as needed using the `margin` or `padding` parameters. The columns defined are always relative to the container, not the parent element.

It is available both, as a HOC (see [asGrid](https://github.com/obartra/reflex/blob/master/src/grid/asGrid.js)) and as an individual component (see [Grid](https://github.com/obartra/reflex/blob/master/src/grid/index.js)).

## API

All parameters are optional 

| Parameter     | Type                             | Valid Values             | Default   |
|---------------|----------------------------------|--------------------------|-----------|
| align         | String / Object                  | top / center / bottom    | stretch   |
| base          | Number                           |                          | 8         |
| dev           | Number                           | 1 / 2 / 3 / 4            | undefined |
| justify       | String / Object                  | left / center / right    | left      |
| margin        | Array / String / Number / Object |                          | [0]       |
| padding       | Array / String / Number / Object |                          | [0]       |
| size          | Number / String / Object         | [1, 12] / fit / auto     | 12        |
| show          | Array / String                   |                          | undefined |
| paddingTop    | Number / String / Object         |                          | undefined |
| paddingRight  | Number / String / Object         |                          | undefined |
| paddingBottom | Number / String / Object         |                          | undefined |
| paddingLeft   | Number / String / Object         |                          | undefined |
| marginTop     | Number / String / Object         |                          | undefined |
| marginRight   | Number / String / Object         |                          | undefined |
| marginBottom  | Number / String / Object         |                          | undefined |
| marginLeft    | Number / String / Object         |                          | undefined |

Note that the `Object` type defined on the properties above applies only when working with responsive layouts where the keys of the object are [displayAliases](https://github.com/obartra/reflex/wiki/ConfigProvider#displayaliases) and values the value to apply when the resolution matches. For instance `<Grid paddingTop={{ large: 3, small: 2 }} />` is only valid if there is a `large` and a `small` display alias defined.

Also note that all [spacing properties](https://github.com/obartra/reflex/wiki/Spacing) can use spacing aliases to define spacing values.

### Align

Vertically aligns the contents of the `Grid`:

[<img src="https://github.com/obartra/reflex/blob/master/img/align.png" width="300" />](https://obartra.github.io/reflex/?selectedKind=%20Grid&selectedStory=Align)

### Base

Indicates the default value to multiply spacing values with. i.e. if base is `8`, a `margin={2}` value becomes `margin: 16px`.

The default is `8` but it can be changed through [ConfigProvider](https://github.com/obartra/reflex/wiki/ConfigProvider). `base` should rarely need to be changed directly on a given component since the goal is for it to be consistent with the rest of the grid.

### Dev

`dev` is ignored in the production build but in dev mode sets different background and text colors to help make sure elements align to the grid when dev mode is enabled. Check the [dev mode](https://github.com/obartra/reflex/wiki/Dev-Mode) section for details.

### Justify

Horizontally aligns the contents of the `Grid`

[<img src="https://github.com/obartra/reflex/blob/master/img/justify.png" width="300" />](https://obartra.github.io/reflex/?selectedKind=%20Grid&selectedStory=Justify)

### Spacing

There are 2 ways to define separation between Grids, `padding` and `margin`. They are both defined following css syntax as explained [here](https://github.com/obartra/reflex/wiki/Spacing).

#### Margin

It's a shorthand for setting `marginTop`, `marginRight`, `marginBottom` and `marginLeft` individually. Values set represent multiples or fractions of gutter size (`24px`). E.g. `margin={1}` is equivalent to `margin: 24px` in css. Similarly, `margin="1 0"` will set vertical margin to `24px` and horizontal one to `0`. Check the [formats section](https://github.com/obartra/reflex/wiki/Spacing#formats) to see the different valid values.

#### Padding

It's a shorthand for setting `paddingTop`, `paddingRight`, `paddingBottom` and `paddingLeft` individually. Values set represent multiples or fractions of base (`8px`). E.g. `padding={1}` is equivalent to `padding: 8px` in css. Similarly, `padding="1 0"` will set vertical pading to `8px` and horizontal one to `0`.

Spacing aliases can be mixed with non alias values. For instance `margin="L 2 0" is valid and so is `padding={['L', 2, 0]}`.

Check the [formats section](https://github.com/obartra/reflex/wiki/Spacing#formats) to see the different valid values.

#### margin[Direction] / padding[Direction]

A number or a spacing alias indicating the margin / padding to apply on that direction as a multiple of `base`.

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
