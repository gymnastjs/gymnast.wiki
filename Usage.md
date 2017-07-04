Reflex goal is to provide a complete layout solution. It has 2 main components:

- [Layout](https://github.com/obartra/reflex/blob/master/src/layout.hoc.js)
- [Grid](https://github.com/obartra/reflex/blob/master/src/grid.hoc.js)

And several derived ones. Derived components are based on `<Grid />` and meant as convenience methods, by extending or setting defaults for `<Grid />`.

If your needs differ you are encouraged to define your own wrappers or [submit a PR](https://github.com/obartra/reflex/blob/master/CONTRIBUTING.md)! Provided derived components are available [here](https://github.com/obartra/reflex/tree/master/src/derived).

- [Offset](https://github.com/obartra/reflex/blob/master/src/derived/offset.js): [wiki](https://github.com/obartra/reflex/wiki/Offset)
- [Root](https://github.com/obartra/reflex/blob/master/src/derived/root.js): [wiki](https://github.com/obartra/reflex/wiki/Root)
- [Col](https://github.com/obartra/reflex/blob/master/src/derived/col.js): [wiki](https://github.com/obartra/reflex/wiki/Col)


## Layout

Layout component is used for elements that take the full width of the page. It defines the different vertical sections like header and footer sections

### API

All parameters are optional

| Parameter | Type   | Valid Values    | Description                                                                     |
|-----------|--------|-----------------|---------------------------------------------------------------------------------|
| fixed     | String | top / bottom    | Positions to top / bottom of the container. It removes it from normal page flow |
| margin    | Array  | 0 / 0.5 / 1 / 2 | Following [spacing](https://github.com/obartra/reflex/wiki/Spacing), you define an array of max length 3 where the items determine if half, full, double or no margin should be applied                  |
| overflow  | String | scrollbars      | Overflows by default, with 'scrollbars' sets vertical scrollbars if needed      |
| type      | String | parent / stretch | 'parent' sets min height to 100%. 'stretch' sizes to fit and default / undefined is sized by its content |


## Grid

Grid is a 12-column system within them. They are infinitely nestable and can also be set a children of Layout.

### API

All parameters are optional

| Parameter | Type   | Valid Values             | Description                                                            |
|-----------|--------|--------------------------|------------------------------------------------------------------------|
| align     | String | top / center / bottom    | vertically aligns the contents of the `Grid`                           |
| justify   | String | left / center / right    | horizontally aligns the contents of the `Grid`                         |
| margin    | Array  | 0 / 0.5 / 1 / 2          | Following [spacing](https://github.com/obartra/reflex/wiki/Spacing), you define an array of max length 3 where the items determine if half, full, double or no margin should be applied           |
| offset    | Number | [1, 11]                  | The number of columns to skip when placing this Grid                   |
| padding   | Array  | 0 / 0.5 / 1 / 2          | Following [spacing](https://github.com/obartra/reflex/wiki/Spacing), you define an array of max length 3 where the items determine if half, full, double or no padding should be applied          |
| size     | Number / String | [1, 12] / fit / auto | The number of columns to size this component, 'fit'                to size to fit the content (regardless of columns) or 'auto' to evenly divide the remaining space with other elements. If omitted it defaults to 12                                                                                                |


