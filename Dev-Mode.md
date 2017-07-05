Dev Mode (`devMode`) is a boolean property set at the `<Layout />` that applies to all its `<Grid />` children.

When enabled, it allows toggling the background color of specific `<Grid />` elements to quickly visualize box boundaries and margins.

`devMode` on its own has no effect unless `<Grid />` components specify a `dev` property (with an integer value in the [1, 4] range). The number indicates the color the `<Grid />` will be painted when `devMode` is enabled.

`devMode` is only enabled when `process.env.NODE_ENV === 'development'` to prevent it from accidentally being shown in production.

How to toggle `devMode` on / off is up to the consumer. For instance, you could toggle it based on some key combination.