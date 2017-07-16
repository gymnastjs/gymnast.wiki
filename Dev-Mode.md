Dev Mode (`devMode`) is a boolean property set at the `<Layout />` that applies to all its `<Grid />` children.

When enabled, it allows toggling the background color of specific `<Grid />` or other `<Layout />` elements to quickly visualize box boundaries and margins.

`devMode` on its own has no effect until `<Grid />` or `<Layout />` components specify a `dev` property with a `1`, `2`, `3`, `4` or `5` value. The number indicates the color the `<Grid />` will be painted when `devMode` is enabled.

`devMode` is only enabled when `process.env.NODE_ENV === 'development'` to prevent it from accidentally being shown in production.

How to toggle `devMode` on / off is up to you. For instance, you could toggle it based on some key press combination.

```jsx
<Grid dev={1}>1</Grid>
<Grid dev={2}>2</Grid>
<Grid dev={3}>3</Grid>
<Grid dev={4}>4</Grid>
<Grid dev={5}>5</Grid>
```

Will be renderered as:

![image](https://user-images.githubusercontent.com/3877773/28245495-1b79ca4a-69bd-11e7-9dcc-526d62965238.png)