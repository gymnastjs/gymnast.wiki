Reflex dev mode consists of 2 tools: overlay and color modes. To initialize them, you need to invoke `initDevMode`:

```js
import reflex from 'xn-reflex'
import 'xn-reflex/dist/reflex.css'

reflex.initDevMode()
```

This registers the keybindings to toggle both modes. Dev mode is only enabled when `process.env.NODE_ENV !== 'production'` to prevent it from accidentally being shown in production. If you really want it in production you can set `force` to `true`:

```js
reflex.initDevMode({ force: true })
```

## Overlay Mode

Pressing `ctrl+shift+k` or `cmd+shift+k` toggles the top level grid overlay and adds guidelines indicators for subgrids. It looks like this:

<img src="https://github.com/obartra/reflex/blob/master/img/devMode.png" width="400px" />

## Color Mode

Pressing `ctrl+shift+s` or `cmd+shift+s` toggles the background color dev mode. It sets the background color of specific `<Grid />` or other `<Layout />` elements to quickly visualize box boundaries and margins.

Color mode on its own has no effect unless `<Grid />` or `<Layout />` components specify a `dev` property with a `1`, `2`, `3`, `4` or `5` value. The number indicates the color the `<Grid />` will be painted when the color dev mode is enabled.

```jsx
<Grid dev={1}>1</Grid>
<Grid dev={2}>2</Grid>
<Grid dev={3}>3</Grid>
<Grid dev={4}>4</Grid>
<Grid dev={5}>5</Grid>
```

Will be rendered as:

<img src="https://github.com/obartra/reflex/blob/master/img/colors.png" width="500px" />

## API

```js
const { toggleOverlay, toggleColor, register, unregister = reflex.initDevMode({
  colorKeyCode: 83,
  overlayKeyCode: 75,
  useCtrl: true,
  useShift: true,
  force: false
})
```

`toggleOverlay` and `toggleColor` can be used to toggle both modes programmatically. `register` and `unregister` bind and unbind the keyboard events. Note that calling `initDevMode` already runs register so you don't need to call it again. `register` is meant to be used only after calling `unregister` to remove the keybindings. The usage of these methods should be relatively rare given that `reflex.initDevMode()` already sets the key bindings for you on development and removes them on production.

If `cmd/ctrl+shift+s` and `cmd/ctrl+shift+k` are not convenient key bindings you can customize them by setting a different `colorKeyCode` or `overlayKeyCode`. Additionally, if you don't want to have to use the `ctrl/cmd` key or `shift` to enable both modes you can toggle `useCtrl` and `useShift`, respectively.
