`ConfigProvider` is an optional, pass-through component that allows customizing Reflex.

## Options

`ConfigProvider` takes the following parameters:

- **spacingAliases** [Object={}]: A key-value object containing the alias as key and the number value as value.
- **displayAliases** [Object={ small: '-599', medium: '600-899', large: '900-' }]: An object with keys as the alias for the media query names and `-` separated values that indicate the max and min resolution.
- **base** [Number=24]: The spacing multiplier, any numbers or aliases set on `margin`s or `padding`s are multiplied by it.

## Examples

To see `ConfigProvider` in action, you can check the live demo [here](https://obartra.github.io/reflex/?selectedKind=Grid&selectedStory=Config%20Provider).

Rendering with the default parameters would look like:

```js
<ConfigProvider spacingAliases={{}} base={24} />
```

You can find all `ConfigProvider` default values at [defaults.json](https://github.com/obartra/reflex/tree/master/src/defaults.json). 

### Base

To customize the different config options, for instance, to set the `base` size to `12` you can do:

```js
<ConfigProvider base={12} />
```

Any `Grid` components in it will now use `12` as `base`. That means that any child `<Grid margin={1} />` will have a `12px` margin on `Grid` on all directions.

### Spacing Aliases

You can define spacing aliases (for `margin` / `padding`) like this:

```js
<ConfigProvider spacingAliases={{ Big: 1.5, Small: 0.5, Regular: 1 }} base={24}>
  <Grid margin="GreatSize" />
  <Grid padding={['Big', 'Small']} />
</ConfigProvider>
```

This allows you to define aliases for common sizes, helping reduce sizing mistakes and giving meaningful values to sizes.

### Display Aliases

By default components are always rendered but you can also hide or show them based on screen width media queries. 

```js
  <Grid show="large">Only visible on large screen widths</Grid>
  <Grid show={['small', 'medium']}>Only visible on small and medium screen widths</Grid>
  <Grid>Always visible</Grid<
```

If you want to define different aliases for media queries, you can set a different `displayAliases` value on `ConfigProvider` like this:

```js
<ConfigProvider displayAliases={{ XL: '801-', L: '601-800', M: '-600' }} base={24}>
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