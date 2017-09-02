`margin` and `padding` both allow the same values using the same syntax.

They follow [css positioning syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/padding#Syntax) in the sense that you can specify 1, 2, 3 or 4 values:

> - One value applies to all four sides.
> - Two values apply first to top and bottom, the second one to left and right.
> - Three values apply first to top, second to left and right and third to bottom.
> - Four values apply to top, right, bottom and left in that order (clockwise).

valid values are limited to `0`, `0.5`, `1` and `2`. `0` means no margin, `0.5` means half of the gutter, `1` is the gutter size and `2` is twice that value.

This value is not configurable for Grids and set to `24px`. If you want to set different a different base, you can do so with the [`<Base/>` Component](https://github.com/obartra/reflex/wiki/Base).

For instance:

- `padding={[1]}` adds `24px` of padding around the element.
- `padding={[0, 0.5, 0, 0]}` adds `12px` of padding to the right of the element
- `padding={[2, 0]}` adds `48px` of vertical padding but none horizontally

A common value is `[0, 0.5, 1]` which is used for positioning elements within the grid which is what `<Col>` does. To see its usage check the [Autoflow](https://obartra.github.io/reflex/?selectedKind=%20Api&selectedStory=Autoflow) example

## Formats

You can input these values in any of the following formats:

- An array, e.g.: `margin={[1, 0]}`
- A comma-separated string, e.g. `margin="1,0"` or `margin="1, 0"`
- A space-separated string, e.g. `margin="1 0"` or `margin="1"`
- A single number, e.g. `margin={1}`

## Direction syntax

When you only want to modify one or two margins, the `margin` syntax can be cumbersome. Instead, you can also specify these values directly by setting `marginTop`, `marginRight`, `marginBottom` and / or `marginLeft`. 

This also applies to `padding` (with the equivalent `paddingTop`, `paddingRight`, `paddingBottom` and `paddingLeft` parameters).

Note that `padding` and `paddingDirection` and `margin` and `marginDirection` cannot be used simultaneously.

The syntax would then look like:

```jsx
<Grid paddingTop={1} paddingLeft={0.5} />
```

## Implementation

`padding` parameter sets the actual padding of the box as expected. Unfortunately, `margin` cannot set the actual margin without distorting the box size. In order for margin to align with the grid, we would need [box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing) to be set to `margin-box` which does not exist in CSS.

To work around that, margin is implemented as a transparent border. Transparent borders are accounted for when setting `box-sizing: border-box`. It becomes clearer when looking at the box model:

![Box Model](https://github.com/obartra/reflex/blob/master/img/boxModel.png)

## Limitations

Because `box-sizing: border-box` is all we can use to ensure the expected width is respected, we have to use borders.

This means that custom borders cannot be set on Grid elements but there are a couple workarounds:

- [outline](https://developer.mozilla.org/en-US/docs/Web/CSS/outline) when you want a border on all corners
- [box-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) without blur radius
- Placing a full size div inside `<Grid />` with an actual border

[CSS Tricks](https://css-tricks.com/snippets/css/multiple-borders/) has some more detailed tips on how to achieve that.
