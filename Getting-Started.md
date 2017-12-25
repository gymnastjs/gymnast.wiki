This guide assumes some familiarity with [React](https://facebook.github.io/react/), [CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS) and the [npm](https://www.npmjs.com/) ecosystem. If you need help getting started, check out [these video series](https://www.awesomereact.com/playlists/getting-started) or ping us on [gitter](https://gitter.im/react-reflex/Lobby).

For an introduction to grid systems in general, check out [this page](https://github.com/obartra/reflex/wiki/Intro-to-Grids).

Reflex is composed of 2 main Components (Grid and Layout):

## Grid

[Grid](https://github.com/obartra/reflex/wiki/Grid) is an infinitely nestable column layout container. It defaults to 12 columns.

```jsx
<Grid> {/* no size defaults to max (12) */}
  <Grid size={4}>A 4 column grid</Grid>
  <Grid size={8}>
    <Grid size={12}>foo</Grid>
  </Grid>
</Grid>
```

This will render a `<Grid>` that itself contains 2 Grids, a size `4` and a size `8` one. Since `4 + 8 = 12`, this takes the full width of the parent one. We can add more `<Grid>` elements and they'll just overflow to the next row as seen [here](https://obartra.github.io/reflex/?selectedKind=%20Grid&selectedStory=Autoflow).

Also note that inside the Grid of size `8` we have another Grid of size `12`. These `12` columns are relative to the size of `<Grid size={8} />`. That's the nestable part. Every time you create a new `<Grid />` it defines 12 new columns within itself.

If you want a different column layout, you can customize it through [ConfigProvider](https://github.com/obartra/reflex/wiki/ConfigProvider):

```jsx
<ConfigProvider columns={15}>
  <Grid /> { /* Now size defaults to 15 */ }
  <Grid size={14} />
</ConfigProvider>
```

## Layout

[Layout](https://github.com/obartra/reflex/wiki/Layout) is a full width layout container that helps with vertical positioning and sizing.

`<Layout>` can only contain `<Layout>` or `<Grid>` components as children. It is used to define different sections of the page.

```jsx
<Layout height="parent">
  <Layout fixed="top">
    <Grid margin="0 XS" padding="0 XS">
      <h1>Header</h1>
    </Grid>
  </Layout>
  <Layout height="auto">
    <Grid margin="S" padding="S XS">
      <h1>Body</h1>
    </Grid>
  </Layout>
</Layout>
```

This example creates a group of `<Layout/>` components to define a header and body sections. Header will be fixed to the top and body will stretch to fit the parent.

## ConfigProvider

Additionally, Reflex can be customized through the usage of this component. It allows changing internal properties like the number of columns or the gutter size and defining aliases for media queries. Check the [ConfigProvider](https://github.com/obartra/reflex/wiki/ConfigProvider) section for more info.

## Other Components

Reflex includes several Components derived from Grid. They are meant as convenience methods and extend or set different default values for `<Grid />`.

If your needs differ you are encouraged to define your own wrappers or [submit a PR](https://github.com/obartra/reflex/blob/master/CONTRIBUTING.md)!

- Offset: [source](https://github.com/obartra/reflex/blob/master/src/offset/index.js), [wiki](https://github.com/obartra/reflex/wiki/Offset)
- Root: [source](https://github.com/obartra/reflex/blob/master/src/root/index.js), [wiki](https://github.com/obartra/reflex/wiki/Root)
- Col: [source](https://github.com/obartra/reflex/blob/master/src/col/index.js), [wiki](https://github.com/obartra/reflex/wiki/Col)

## Responsive Layouts

Reflex has support for responsive layouts out of the box. If you want to see how to adapt your layout to multiple screen sizes and orientations, check [Responsive Grids](https://github.com/obartra/reflex/wiki/Responsive-Grids) for more info.

## Dev Mode

To simplify page creation you can use the `<Dev />` component which will create a top level grid to have positioning guides. You can find more information [here](https://github.com/obartra/reflex/wiki/Dev).
