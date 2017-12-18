## Use the Production Build

If you’re benchmarking or experiencing performance problems with Reflex, make sure you’re testing with the minified production build.

By default, Reflex includes many helpful warnings. These warnings are very useful in development. However, they make React larger and slower so you should make sure to use the production version when you deploy the app.

## Single-File Builds

We offer production-ready versions of Reflex as a single file:

```js
<script src="https://unpkg.com/xn-reflex"></script>
```

Remember that only Reflex files ending with `.min.js` are suitable for production.

## webpack

For the most efficient webpack production build, make sure to include these plugins in your production configuration:

```js
new webpack.DefinePlugin({
  'process.env.NODE_ENV': JSON.stringify('production')
}),
new webpack.optimize.UglifyJsPlugin()
```

You can learn more about this in [webpack documentation](https://webpack.js.org/guides/production/).

Remember that you only need to do this for production builds. You shouldn’t apply `UglifyJsPlugin` or `DefinePlugin` with 'production' value in development because they will hide useful Reflex warnings.