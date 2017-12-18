Reflex `<Dev />` components provides an overlay to validate adherence to the grid. During development, import and append `<Dev/>` to your pages. It doesn't render anything by default but pressing `ctrl+shift+k` or `cmd+shift+k` will toggle it.

```jsx
import * as React from 'react'
import { Dev } from 'xn-reflex'

export default function MyPage() {
  return (<>
    <Dev />
    {/* other components */}
  </>)
}
```

This adds the `<Dev/>` component to your page and it looks something like:

<img src="https://github.com/obartra/reflex/blob/master/img/devMode.png" width="500px" />

## Customization

If `cmd/ctrl+shift+k` is not a convenient key binding you can customize the default behavior with:

```jsx
import * as React from 'react'
import { Dev } from 'xn-reflex'

export const MyCustomDev = () => (<Dev
  keyCode={'R'.charCodeAt(0)}
  useCtrl={false}
  useShift={false}
/>)
```


## Production Build

`<Dev/>` is replaced with a [no-op](https://en.wikipedia.org/wiki/NOP) for production builds. 

This is done for both, to optimize the bundle size and to avoid accidentally shipping the layout toggle mode.

To read more about how Reflex optimizes production builds, check the [Production Builds section](https://github.com/obartra/reflex/wiki/Production-Builds)

## Limitations

`<Dev/>` only works on React 16+ since it relies on [React Portals](https://reactjs.org/docs/portals.html) to implement the top level overlay.
