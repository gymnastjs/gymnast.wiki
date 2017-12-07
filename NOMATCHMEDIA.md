[window.matchMedia](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia) is not supported, media queries will not work.

Reflex relies on `window.matchMedia` API to be able to set layout breakpoints (responsive layout) efficiently.

This error may occur when running Reflex on an environment where either `window` or `window.matchMedia` are not available.

`window` may not be available if running on a non web environment (e.g. `Node`) and `window.matchMedia` is not available on old browsers.

That being said, all Reflex supported browsers support `matchMedia`:

[![Sauce Test Status](https://saucelabs.com/browser-matrix/reflex.svg)](https://saucelabs.com/u/reflex)