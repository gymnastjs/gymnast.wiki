`<Layout />` Component allows positioning of full width sections of a page. Code is available [here](https://github.com/obartra/reflex/blob/master/src/layout.hoc.js).

It defines the different vertical sections like header and footer sections. The different stories within the "Examples" section of the [storybook demo](https://obartra.github.io/reflex/?selectedKind=%20Examples) showcase its usage.

### API

All parameters are optional

| Parameter | Type   | Valid Values    | Description                                                                     |
|-----------|--------|-----------------|---------------------------------------------------------------------------------|
| fixed     | String | top / bottom    | Positions to top / bottom of the container. It removes it from normal page flow |
| margin    | Array  | 0 / 0.5 / 1 / 2 | Following [spacing](https://github.com/obartra/reflex/wiki/Spacing), you define an array of max length 3 where the items determine if half, full, double or no margin should be applied                  |
| overflow  | String | scrollbars      | Overflows by default, with 'scrollbars' sets vertical scrollbars if needed      |
| type      | String | parent / stretch | 'parent' sets min height to 100%. 'stretch' sizes to fit and default / undefined is sized by its content |
