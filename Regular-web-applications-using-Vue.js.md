**ES6:**

You can you full featured ES2015+ in your app, if you need some polyfill, just `import 'babel-polyfill'` without installing it.

**PostCSS:**

We use PostCSS with [cssnext](http://cssnext.io/) plugin, feel free to add more to or override the plugins section:

`vbuild.js`

```js
export default {
  webpack(config, options) {
    config.postcss = [
      ...config.postcss,
      // your plugins
    ]
  }
}
```

**Image (png/jpg/gif/svg)**

We inline images whose size is smaller than 1kb, the others will be dumped into the dist directory.