`margin` and `padding` both allow the same values using the same syntax.

They follow [css positioning syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/padding#Syntax) in the sense that you can specify 1, 2, 3 or 4 values:

> - One value applies to all four sides.
> - Two values apply first to top and bottom, the second one to left and right.
> - Three values apply first to top, second to left and right and third to bottom.
> - Four values apply to top, right, bottom and left in that order (clockwise).

valid values are limited to `0`, `0.5`, `1` and `2` and passed as an array. `0` means no margin, `0.5` means half of the gutter, `1` is the gutter size and `2` is twice that value.

This value is not configurable at the moment and set to `24px`.

For instance:

- `padding={[1]}` adds `24px` of padding around the element.
- `padding={[0, 0.5, 0, 0]}` adds `12px` of padding to the right of the element
- `padding={[2, 0]}` adds `48px` of vertical padding but none horizontally

A common value is `[0, 0.5, 1]` which is used for positioning elements within the grid