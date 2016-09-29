When you are using `vbuild.js` you can specific options for development or production mode only:

```js
export default {
  // works in `--dev/--watch` mode, dumped into `./dist-stage` directory
  development: {
    dist: 'dist-stage'
  },
  // works in build mode, dumped into `./dist-production` directory
  // lint code in production mode
  production: {
    dist: 'dist-production',
    lint: true
  }
}
```