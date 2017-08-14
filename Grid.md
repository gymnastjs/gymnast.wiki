Grid is an infinitely nestable 12 column layout container. By default it has no margins or paddings but they can be added as needed using the `margin` or `padding` parameters. The columns defined are always relative to the container, not the parent element.

Note that while `<Grid/>` is a considered a core component, it's actually derived from [`<Base />`](https://github.com/obartra/reflex/wiki/Base)

## API

All parameters are optional

| Parameter     | Type            | Valid Values             | Default   |
|---------------|-----------------|--------------------------|-----------|
| align         | String          | top / center / bottom    | top       |
| justify       | String          | left / center / right    | left      |
| margin        | Array           | 0 / 0.5 / 1 / 2          | [0]       |
| padding       | Array           | 0 / 0.5 / 1 / 2          | [0]       |
| size          | Number / String | [1, 12] / fit / auto     | 12        |
| paddingTop    | Number          | 0 / 0.5 / 1 / 2          | undefined |
| paddingRight  | Number          | 0 / 0.5 / 1 / 2          | undefined |
| paddingBottom | Number          | 0 / 0.5 / 1 / 2          | undefined |
| paddingLeft   | Number          | 0 / 0.5 / 1 / 2          | undefined |
| marginTop     | Number          | 0 / 0.5 / 1 / 2          | undefined |
| marginRight   | Number          | 0 / 0.5 / 1 / 2          | undefined |
| marginBottom  | Number          | 0 / 0.5 / 1 / 2          | undefined |
| marginLeft    | Number          | 0 / 0.5 / 1 / 2          | undefined |

### Align

[Example](https://obartra.github.io/reflex/?selectedKind=%20Grid&selectedStory=Align)

Vertically aligns the contents of the `Grid`:

<img src="https://github.com/obartra/reflex/blob/master/img/align.png" width="300" />

### Justify

[Example](https://obartra.github.io/reflex/?selectedKind=%20Grid&selectedStory=Justify)

Horizontally aligns the contents of the `Grid`

<img src="https://github.com/obartra/reflex/blob/master/img/justify.png" width="300" />

### Spacing

There are 2 ways to define separation between Grids, `padding` and `margin`. They are both defined following css syntax as explained [here](https://github.com/obartra/reflex/wiki/Spacing).

#### Margin

You can define an array of max length 3 where the items determine if half, full, double or no margin should be applied.

#### Padding

You can define an array of max length 3 where the items determine if half, full, double or no padding should be applied.

#### margin[Direction] / padding[Direction]

A number indicating if half, full, double or no margin / padding should be applied on that direction.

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
<Grid margin={[0, 0.5]} padding={[0, 1]} />
  <Grid />
  {/* ... */}
</Grid>
```
