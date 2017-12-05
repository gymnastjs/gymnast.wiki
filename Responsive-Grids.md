Reflex is a fully responsive layout solution. It adjusts column width based on page width (until min or max width are reached) and allows defining additional breakpoints to adjust your layout to different screen widths.

Some Grid systems allow setting classes that will switch columns from stacked to horizontal depending on the screen size. For instance:

| Small Screen | Large Screen |
|--------------|--------------|
| <img src="https://github.com/obartra/reflex/blob/master/img/responsiveVertical.png" width="150" /> | <img src="https://github.com/obartra/reflex/blob/master/img/responsiveHorizontal.png" width="600" /> |

This is really convenient for static sites but less so for single page apps where the layout can change significantly between sizes and elements be placed in disjoint locations.

To achieve responsive layouts, Reflex defines some `displayAliases` for you as detailed in the [ConfigProvider](https://github.com/obartra/reflex/wiki/ConfigProvider#display-aliases). With them you can now:

```jsx
<Grid show="large">Visible on large screens</Grid>
<Grid show={['medium', 'small']}>Visible on medium or small screens</Grid>
```

Some properties also allow passing an Object that customizes the behavior depending on the resolution. For instance:

```jsx
<Grid size={{ large: 6, medium: 4, small: 2 }}>Always visible but size changes depending on screen size</Grid>
```

If you want to define custom breakpoints you can use `ConfigProvider` and provide custom display aliases.

The first approach is inspired on [react-responsive](https://github.com/contra/react-responsive) but has a smaller footprint at the expense of supporting a limited set of media queries. If you want more flexibility you can use `react-responsive` like follows:

```jsx
<MediaQuery minDeviceWidth={1224}>
  <Grid>Visible on desktop or laptop</Grid>
</MediaQuery>
<MediaQuery maxDeviceWidth={1224}> 
 <Grid>Visible on tablet or mobile phone</Grid>
</MediaQuery>
```