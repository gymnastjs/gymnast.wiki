`<Grid />` defines an infinitely nestable, 12-column layout. By default it has no margins or paddings but they can be added as needed using the `margin` or `padding` parameters. The columns defined are always relative to the container, not the parent element.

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
