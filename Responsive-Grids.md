Reflex automatically adjusts column and page width and defines media query breakpoints. [ConfigProvider](https://github.com/obartra/reflex/wiki/ConfigProvider) allows customizing these values.

Breakpoints are determined by the [displayAliases](https://github.com/obartra/reflex/wiki/ConfigProvider#display-aliases) property. With them you can toggle visibility of components:

```jsx
<Grid show="large">Visible on large screens</Grid>
<Grid show={['medium', 'small']}>Visible on medium or small screens</Grid>
```

And customize values depending on the matching media query:

```jsx
<Grid
  size={{
    large: 6,
    medium: 4,
    small: 2
  }}
 margin={{
   large: 'L',
   medium: 'M',
   small: 'S'
 }}
>
  Always visible but size and margin changes depending on screen size
</Grid>
```

All properties except `base`, `className` and `innerRef` accept an object to customize the behavior for the matching display alias.

For instance, you can switch columns from stacked to horizontal depending on the screen size like this:

| Small Screen | Large Screen |
|--------------|--------------|
| <img src="https://github.com/obartra/reflex/blob/master/img/responsiveVertical.png" width="150" /> | <img src="https://github.com/obartra/reflex/blob/master/img/responsiveHorizontal.png" width="600" /> |

```jsx
const size = {
  large: 4,
  medium: 4,
  small: 12
} 

<Grid size={size} />
<Grid size={size} />
<Grid size={size} />
```

This approach is inspired on [react-responsive](https://github.com/contra/react-responsive) but it has a smaller footprint at the expense of supporting a limited set of media queries. If you want more flexibility you can use `react-responsive` like follows:

```jsx
<MediaQuery minDeviceWidth={1224}>
  <Grid>Visible on desktop or laptop</Grid>
</MediaQuery>
<MediaQuery maxDeviceWidth={1224}> 
 <Grid>Visible on tablet or mobile phone</Grid>
</MediaQuery>
```