Run `grunt build` to generate the file `sigma.require.js` in the `build/` directory.

Then use the `shim` option of Require as follows:

```js
require.config({
    paths: {
        'sigma': 'path/to/sigma.require'
    },
    shim: {
        'sigma': {
            exports: 'sigma'
        }
    }
});
```

source: <https://github.com/jacomyal/sigma.js/issues/396>