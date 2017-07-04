The top `<Grid/>` element of the page should be a child of a `<Layout />` component. That element should also be a `<Root />` element.

`Root` takes children but no parameters, it is used to limit the size of the page content and keep it centered within the page.

## Rationale

`<Root />` is derived from `<Grid />`. It sets size to `12` and coerces margins and paddings to specific values to define the top `<Grid />` and ensure content is set at max 1224px.

It is meant as a shortcut for the top level Grid. If you don't use it, you may want to enable dev mode 

## Usage

A `<Root/>` component should only be used as a direct child of a `<Layout />` component:

```javascript
import { Root, Layout } from 'reflex'

<Layout>
  <Root>
   <!-- Page Content -->
  </Root>
</Layout>
```
