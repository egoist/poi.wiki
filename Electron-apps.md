**Our aim is to develop Electron app with hot reloading enabled.**

First, update your Electron app entry `main.js` to:

```js
...
if (process.env.NODE_ENV === 'development') {
  mainWindow.loadURL('file://' + __dirname + '/path/to/index.dev.html')
} else {
  mainWindow.loadURL('file://' + __dirname + '/path/to/bundled/index.html')
}
...
```

Then create an `index.dev.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>App</title>
  </head>
  <body>
    <app></app>
    <script src="http://localhost:4000/assets/bundle.js"></script>
  </body>
</html>
```

Finally:

```bash
# tab a
$ vbuild --dev --entry ./path/to/vue/app/entry

# tab b
$ NODE_ENV=development electron main.js
```

Or you can use [concurrently](https://github.com/kimmobrunfeldt/concurrently) to run these two commands in the same tab.

-

**External modules:**

You don't want to bundle some modules together with your app, use `externals` to exclude:

vbuild.js:

```js
export default {
  webpack(config) {
    config.externals = ['github', 'mysql']
  }
}
```