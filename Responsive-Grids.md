Reflex is responsive in the sense that column widths adjust to page width (until max-width is reached) but it does not offer the option to automatically change the layout on its own

Some Grid systems allow setting classes that will switch columns from stacked to horizontal depending on the screen size. For instance:

| Small Screen | Large Screen |
|--------------|--------------|
| <img src="https://user-images.githubusercontent.com/3877773/28272119-614c38c0-6abf-11e7-8e97-8eaaa9cef498.png" width="150" /> | <img src="https://user-images.githubusercontent.com/3877773/28272125-649a2348-6abf-11e7-9983-1b63581f4038.png" width="600" /> |

This is really convenient for static sites but less so for single page apps where the layout can change significantly between sizes and elements be placed in disjoint locations.

To achieve responsive layouts, one option is to combine Reflex with [react-responsive](https://github.com/contra/react-responsive). With it you could then:

```jsx
  <MediaQuery minDeviceWidth={1224}>
    <Grid>Visible on desktop or laptop</Grid>
  </MediaQuery>
  <MediaQuery maxDeviceWidth={1224}>
    <Grid>Visible on tablet or mobile phone</Grid>
  </MediaQuery>
```

In the future we may add similar functionality directly to Reflex but for the time being this allows you to define different layouts for different resolutions.