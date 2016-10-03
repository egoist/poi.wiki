## ES6

You can you full featured ES2015+ in your app, if you need some polyfill, just `import 'babel-polyfill'` without installing it.

## PostCSS

We use PostCSS with [cssnext](http://cssnext.io/) plugin.

### Autoprefixer

Default autoprefixer browser list is `['> 5%', 'last 2 version', 'ie > 8']`, you can override it in `vue.config.json`:

```js
{
  "browsers": ["ie > 10"]
}
```

## Image (png/jpg/gif/svg)

We inline images whose size is smaller than 1kb, the others will be dumped into the dist directory.

## ESLint

You can lint your JS code! with `--lint` option or define it in `vue.config.json`:

```js
{
  "lint": true
}
```

If you want to add some custom ESLint rules:

```js
{
  "eslint": {
    "rules": {"semi": [2, "always"]}
  }
}
```

Remember, it extends the base config [eslint-config-egoist-vue](https://github.com/egoist/eslint-config-egoist-vue)