**Our aim is to develop Electron app with hot reloading enabled.**

### Steps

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
$ vbuild ./path/to/vue/app/entry --dev

# tab b
$ npm install -g electron-prebuilt # if you don't have electron in your path
$ NODE_ENV=development electron main.js
```

### concurrently

Or you can use [concurrently](https://github.com/kimmobrunfeldt/concurrently) to run these two commands in the same tab.

```bash
$ npm install --save-dev concurrently # or -g
```

Update your npm scripts to:

```
{
  "scripts": {
    "electron": "NODE_ENV=development electron main.js",
    "app": "vbuild --electron --dev --silent",
    "all": "concurrently --kill-others \"npm run electron\" \"npm run app\""
  }
}
```

Run `npm run all` to emit both.

-

**External modules:**

You don't want to bundle some modules together with your app, use `externals` to exclude:

vbuild.js:

```js
export default {
  webpack(config) {
    config.externals = {
      mysql: 'commonjs mysql'
    }
  }
}
```

Or use the `ExternalsPlugin` plugin:

```js
new webpack.ExternalsPlugin('commonjs2', [
  'markdown-it-katex'
])
```