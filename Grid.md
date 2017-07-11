Grid is an infinitely nestable 12 column layout container. By default it has no margins or paddings but they can be added as needed using the `margin` or `padding` parameters. The columns defined are always relative to the container, not the parent element.

## Sizing

The `size` parameter can take values from `1` through `12` (inclusive) and their use should be preferred over `'auto'` or `'fit'`.

`'fit'`: The Grid will be sized to fit its content
`'auto'`: The Grid will be size to fill the remaining space

Note that when you are using `'fit'` or `'auto'` elements will no longer overflow as expected because they won't be tied to the Grid anymore.

You can see usage examples of `'fit'` on the tab navigation on the [report page](https://obartra.github.io/reflex/?selectedKind=%20Examples&selectedStory=Report) example.

## Spacing

There are 2 ways to define separation between Grids, `padding` and `margin`. They are both defined following css syntax as explained [here](https://github.com/obartra/reflex/wiki/Spacing).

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

## Offset

Some 12 column grid layouts offer an offset parameter, to skip certain columns. We have intentionally removed this feature since we believe most layouts can be achieved without it. For any edge cases where that's not the case, we also provide an additional component named [Offset](https://github.com/obartra/reflex/wiki/Offset).

To use Offset you simply add it before the column:

```jsx
import { Grid, Offset } from 'xn-reflex'

<Grid>
  <Offset size={5} />
  <Grid size={5}>from columns 6 to 10</Grid>
</Grid>
```

## API

All parameters are optional

| Parameter | Type   | Valid Values             | Description                                                            |
|-----------|--------|--------------------------|------------------------------------------------------------------------|
| align     | String | top / center / bottom    | vertically aligns the contents of the `Grid`                           |
| justify   | String | left / center / right    | horizontally aligns the contents of the `Grid`                         |
| margin    | Array  | 0 / 0.5 / 1 / 2          | Following [spacing](https://github.com/obartra/reflex/wiki/Spacing), you define an array of max length 3 where the items determine if half, full, double or no margin should be applied           |
| offset    | Number | [1, 11]                  | The number of columns to skip when placing this Grid                   |
| padding   | Array  | 0 / 0.5 / 1 / 2          | Following [spacing](https://github.com/obartra/reflex/wiki/Spacing), you define an array of max length 3 where the items determine if half, full, double or no padding should be applied          |
| size     | Number / String | [1, 12] / fit / auto | The number of columns to size this component, 'fit'                to size to fit the content (regardless of columns) or 'auto' to evenly divide the remaining space with other elements. If omitted it defaults to 12                                                                                                |
