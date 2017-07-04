A child `<Grid/>`, meant to be be placed next to other `<Grid />`s and autoflow. In order to account for autoflow, it assumes that it is placed in a grid with half margin on each side, no margin top and full bottom margin.

It is defined [here](https://github.com/obartra/reflex/blob/master/src/derived/col.js) and you can see the usage on the [autoflow example](https://obartra.github.io/reflex/?selectedKind=%20Api&selectedStory=Autoflow):

![Autoflow Example](https://github.com/obartra/reflex/blob/master/storybook/stories/api/autoflow.spec.png)

## Usage

In most cases, if the parent container defines half left and right margins you can use `<Col/>` as is, with a size parameter. If you want to modify individual margins you can set a different `marginTop`, `marginRight`, `marginBottom` or `marginLeft` parameters.