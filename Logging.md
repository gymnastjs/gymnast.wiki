Reflex includes a simple logger that can be customized to match your needs.

By default it uses `console` and reports all warnings and errors. The production build only includes the error code (you can find descriptions [here](https://github.com/obartra/reflex/wiki/Debugging)). The development one also includes a short description and link to its respective wiki page.

To change the logging level you can call `log.setLevel` like this:

```js
import { log } from 'xn-reflex'

log.setLevel('error')
```

To customize the logger itself, you can call:

```js
import { log } from 'xn-reflex'

const newLogger = {
  info: () => null,
  warn: () => null,
  error: async (...err) => 
    await fetch('/report', {
      method: "post",
      body: JSON.stringify(err)
    })
}

log.setLogger(newLogger)
```

This allows you to track and report client side layout errors. If you prefer to throw when errors occur, you could do something like:

```js
import { log } from 'xn-reflex'

const newLogger = {
  info: console.info.bind(console),
  warn: console.warn.bind(console),
  error: (...err) => {
    throw new Error(err.join(', '))
  }
}

log.setLogger(newLogger)
```
