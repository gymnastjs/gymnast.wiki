`ConfigProvider` is an optional, pass-through component that allows customizing Reflex.

## Options

`ConfigProvider` takes the following parameters:

- **spacingAliases** [Object={}]: A key-value object containing the alias as key and the number value as value.
- **base** [Number=24]: The spacing multiplier, any numbers or aliases set on `margin`s or `padding`s are multiplied by it.

## Examples

To see `ConfigProvider` in action, you can check the live demo [here](https://obartra.github.io/reflex/?selectedKind=Grid&selectedStory=Config%20Provider).

Rendering with the default parameters would look like:

```js
<ConfigProvider spacingAliases={{}} base={24} />
```

You can find all `ConfigProvider` default values at [defaults.json](https://github.com/obartra/reflex/tree/master/src/defaults.json). To customize them, for instance, to set the `base` size to `12` you can do:

```js
<ConfigProvider base={12} />
```

Any `Grid` components in it will now use `12` as `base`. That means that any child `<Grid margin={1} />` will have a `12px` margin on `Grid` on all directions. Additionally, defining aliases you can do:

```js
<ConfigProvider spacingAliases={{ Big: 1.5, Small: 0.5, Regular: 1 }} base={24}>
  <Grid margin="GreatSize" />
  <Grid padding={['Big', 'Small']} />
</ConfigProvider>
```

This allows you to define aliases for common sizes, helping reduce sizing mistakes and giving meaningful values to sizes.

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