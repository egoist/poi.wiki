## ES6

You can you full featured ES2015+ in your app, if you need some polyfill, just `import 'babel-polyfill'` without installing it.

## PostCSS

We use PostCSS with [cssnext](http://cssnext.io/) plugin, feel free to add more to or override the plugins section in `vbuild.js`:

```js
export default {
  webpack(config, options) {
    config.vue.postcss = [
      ...config.vue.postcss,
      // your plugins
    ]
  }
}
```

### Autoperfixer

Default autoprefixer browser list is `['> 5%', 'last 2 version', 'ie > 8']`, you can override it in `vbuild.js`:

```js
export default {
  browsers: ['ie > 10']
}
```

## Image (png/jpg/gif/svg)

We inline images whose size is smaller than 1kb, the others will be dumped into the dist directory.

## ESLint

You can lint your JS code! with `--lint` option or define it in `vbuild.js`:

```js
export default {
  lint: true
}
```

If you want to add some custom ESLint rules:

```js
export default {
  eslint: {
    rules: {semi: [2, 'always']}
  }
}
```

Remember, it extends the base config [eslint-config-xo-space](https://github.com/sindresorhus/eslint-config-xo-space)