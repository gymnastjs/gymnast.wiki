You cannot define margin or padding and a direction at the same time.

For instance <Grid marginBottom="S" margin="L" /> is invalid because it's ambiguous (is "S" or "L" valid for margin bottom?).

If you want to define a different bottom margin value you can do so by either specifying all margins as individual props (marginTop, marginRight, marginBottom, marginLeft) or using the shorthand syntax, as follows:

<Grid margin="L L S" />