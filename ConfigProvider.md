`ConfigProvider` is an optional, pass-through component that allows customizing Reflex's [default values](https://github.com/obartra/reflex/blob/master/src/defaults.json).

## Properties

Any property set through `ConfigProvider` overrides the matching default value entirely. i.e. properties override, they are not merged with default values.

`ConfigProvider` can take any of the following properties:

### base

`base` is the core unit used in Reflex. It defaults to `8`. All values provided to reflex are treated as multiples of `base`. e.g. if we wanted to set base to `10px` we would do:

```js
<ConfigProvider base={10} />
```

Now if we define `<Grid margin={2} />` it becomes something like:

```css
margin: calc(10px * 2);
```

### spacingAliases

`spacingAliases` allow defining [margin and padding values](https://github.com/obartra/reflex/wiki/Spacing) as variables. With them, you can specify `margin="M"` instead of `margin={2}`. This enables a single language with design that helps prevent pixel pushing by abstracting pixel values to a spacing system and limiting valid values.

`spacingAliases` are defined as a key-value object where the aliases are keys and the values are `base` multipliers. In other words, values are multiples of the `base` size. E.g. if `base` is `8` and alias `M` is set to `2`, then `M` will equal `8 * 2 = 16px`.

`spacingAliases` can be used on all spacing props.

The following defaults are provided:

| Alias | Value |
| ----- | ----- |
| XS    | 0.5   |
| S     | 1     |
| M     | 2     |
| L     | 3     |
| XL    | 4     |
| 2XL   | 6     |

Half sizes (e.g. `S/2` is `0.5`) for values greater than `XS` are included as well.

If you want to customize these defaults, you could define:

```js
<ConfigProvider spacingAliases={{ Big: 1.5, Small: 0.5, Regular: 1 }} base={24}>
  <Grid margin="GreatSize" />
  <Grid padding={['Big', 'Small']} />
</ConfigProvider>
```

### displayAliases

`displayAliases` is how `Reflex` enables responsive layouts. It's an object that contains aliases as keys and an object defining the relevant media queries as value.

For instance, the object below would define an alias named `"smallLandscape"` that applies when the device is in landscape mode *and* the screen width is `600px` or below

```javascript
{
  "smallLandscape": {
    "maxWidth": "600px",
    "orientation": "landscape"
  },
  // ...
}
```

The following keys are supported: `minWidth`, `maxWidth`, `minHeight`, `maxHeight`, `aspectRatio` and `orientation`, and the following defaults are provided:

| Alias  | Value                                        |
| ------ | -------------------------------------------- |
| small  | { "maxWidth": "599px" }                      |
| medium | { "minWidth": "600px", "maxWidth": "899px" } |
| large  | { "minWidth": "900px" }                      |

These values can be consumed in 2 ways: through the `show` property on `Grid` and `Layout` components and using the object format for properties that allow it (e.g. `<Grid size={{ small: 4, large: 6 }} />`).

By default components are always rendered but you can also hide or show them based on screen width media queries. For instance:

```js
  <Grid show="large">Only visible on large screen widths</Grid>
  <Grid show={['small', 'medium']}>Only visible on small and medium screen widths</Grid>
  <Grid>Always visible</Grid<
```

And customizing the aliases:

```js
<ConfigProvider displayAliases={{
  XL: { minWidth: '801px' },
  L: { minWidth: '601px', maxWidth: '800px' },
  M: { maxWidth: '600px' }
}} base={24}>
  <Grid show="XL">Only visible on XL screen widths</Grid>
  <Grid show={['L', 'M']}>Only visible on L and M screen widths</Grid>
  <Grid>Always visible</Grid<
</ConfigProvider>
```

See the [Responsive Grids](https://github.com/obartra/reflex/wiki/Responsive-Grids) section for additional details.

## React 15.5 limitations

Because `ConfigProvider` renders its children directly, you must use React 16 or above if you want to return more than one element.

For instance, the following will not work using React 15.5 or below:

```js
<ConfigProvider base={12}>
  <Grid size={2} />
  <Grid size={10} />
</ConfigProvider>
```

But the following cases would:

```js
<ConfigProvider base={12}>
  <div>
    <Grid size={2} />
    <Grid size={10} />
  </div>
</ConfigProvider>
```

```js
<ConfigProvider base={12}>
  <Grid size={2} />
</ConfigProvider>
```