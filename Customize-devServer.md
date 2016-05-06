In `vbuild.js`:

```js
export default {
  wrap(app) {
    app.use('/static', require('express').static('./'))
    // whatever, it's up to you
  }
}
```