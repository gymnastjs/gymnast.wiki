This guide assumes some familiarity with [React](https://facebook.github.io/react/), [CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS) and the [npm](https://www.npmjs.com/) ecosystem. If you need help getting started, check out [these video series](https://www.awesomereact.com/playlists/getting-started) or ping us on [gitter](https://gitter.im/react-reflex/Lobby).

Reflex is composed of 2 main Components (Grid and Layout):

- [Layout](https://github.com/obartra/reflex/wiki/Layout)
- [Grid](https://github.com/obartra/reflex/wiki/Grid)

## Grid

You can think of Grid as an infinitely nestable 12 column grid layout container. For instance:

```jsx
<Grid> {/* no size defaults to 12*/}
  <Grid size={4}>A 4 column grid</Grid>
  <Grid size={8}>
    <Grid size={12}>foo</Grid>
  </Grid>
</Grid>
</Grid>
```

This will render a `<Grid>` that itself contains 2 Grids, a size `4` and a size `8` one. Since `4 + 8 = 12`, this takes the full width. We can add more `<Grid>` elements and they'll just overflow to the next row as seen [here](https://obartra.github.io/reflex/?selectedKind=%20Api&selectedStory=Autoflow).

Also note that inside the Grid of size `8` we have another Grid of size `12`. These `12` columns are relative to the size of `<Grid size={8} />`. That's the nestable part. Every time you create a new `<Grid />` it defines 12 columns within itself.

### Sizing

The `size` parameter can take values from `1` through `12` (inclusive) and their use should be preferred over `'auto'` or `'fit'`.

`'fit'`: The Grid will be sized to fit the content
`'auto'`: The Grid will be size to fill the remaining space

Note that when you are using `'fit'` or `'auto'` elements will no longer overflow as expected because they won't be tied to the Grid anymore.

You can see usage examples of `'fit'` on the tab navigation on the [report page](https://obartra.github.io/reflex/?selectedKind=%20Examples&selectedStory=Report) example.

### Offset

Some 12 column grid layouts offer an offset parameter, to skip certain columns. We have intentionally removed this feature since we believe most layouts can be achieved without it. For any edge cases where that's not the case, we also provide an additional component named [Offset](https://github.com/obartra/reflex/wiki/Offset).

To use Offset you simply add it before the column:

```jsx
import { Grid, Offset } from 'xn-reflex'

<Grid>
  <Offset size={5} />
  <Grid size={5}>from columns 6 to 10</Grid>
</Grid>
```