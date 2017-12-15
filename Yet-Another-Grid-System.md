## Why another Grid System?

This is a fair question, with so many different grid systems out there, why another one?

[Angular Material](https://material.angularjs.org/latest/layout/introduction) offers one, so does [Bootstrap](https://getbootstrap.com/css/#grid). There's [Bulma](http://bulma.io/documentation/grid/columns/), [Materialize](http://materializecss.com/grid.html), [Skeleton](http://getskeleton.com/), [Neat](http://neat.bourbon.io/docs/latest/), [Simple Grid](https://thisisdallas.github.io/Simple-Grid/), [Wizardry Grids](https://csswizardry.com/csswizardry-grids/), [Profound Grid](http://www.profoundgrid.com/), [Griddle](https://necolas.github.io/griddle/), [Responsive Grid System](http://www.responsivegridsystem.com/), [RWD Grid](http://rwdgrid.com/demo/), [Flexbox Grid](http://flexboxgrid.com/) and many others.

So, why do we need another one?

[![](https://github.com/obartra/reflex/blob/master/img/standards.png)](https://xkcd.com/927/)

These grid systems provide the basic page structure, the same way that a styleguide provides you with the different components to use, but we still need to write the code that glues them together. Some containers may need additional padding, some won't, maybe we want a card that has a full bleed on only one side.

Reflex makes the assumption that all margins and paddings you'll need are fractions or multiples of the gutter size. So it makes it easy to add and modify them, directly, as part of the library.

By doing that, we eliminate most of the glue code with styleguide.