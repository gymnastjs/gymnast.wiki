Reflex uses [css-in-js](https://github.com/jxnblk/cxs) to provide its customization options. This means that consumers with strict [Content Security Policies](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) may need to whitelist reflex's behavior in order to allow it to inject style tags directly onto the page.

You can work around this with a nonce attribute. Reflex will look for a globally exposed value at `window.__webpack_nonce__` to apply as a nonce attribute to the style tag it injects. This authorizes the injected style tag as "safe" content on the page.

## why `__webpack_nonce__`

While you don't have to use webpack to consume reflex, webpack provides an [undocumented nonce feature](https://github.com/webpack/webpack/issues/455). Reflex is treating this as the "standard" approach for applying nonce attributes to injected content. It is also the [same approach](https://github.com/styled-components/styled-components/pull/1022) styled-components, another popular css-in-js library, uses to apply nonce attributes.