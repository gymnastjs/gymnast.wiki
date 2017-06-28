Reflex goal is to provide a complete layout solution. It has 2 main components:

- Layout
- Grid

## Layout

Layout component is used for elements that take the full width of the page. It defines the different vertical sections like header and footer sections

### API

All parameters are optional

| Parameter | Type   | Valid Values    | Description                                                                     |
|-----------|--------|-----------------|---------------------------------------------------------------------------------|
| fixed     | String | top / bottom    | Positions to top / bottom of the container. It removes it from normal page flow |
| margin    | Array  | 0 / 0.5 / 1 / 2 | Following [css positioning syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/padding#Syntax), you define an array of max length 3 where the items determine if half, full, double or no margin should be applied           |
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
| margin    | Array  | 0 / 0.5 / 1 / 2          | Following [css positioning syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/padding#Syntax), you define an array of max length 3 where the items determine if half, full, double or no margin should be applied                                                                                                 |
| offset    | Number | [1, 11]                  | The number of columns to skip when placing this Grid                   |
| padding   | Array  | 0 / 0.5 / 1 / 2          | Following [css positioning syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/padding#Syntax), you define an array of max length 3 where the items determine if half, full, double or no padding should be applied                                                                                                |
| size     | Number / String | [1, 12] / fit / auto | The number of columns to size this component, 'fit'                to size to fit the content (regardless of columns) or 'auto' to evenly divide the remaining space with other elements. If omitted it defaults to 12                                                                                                |


