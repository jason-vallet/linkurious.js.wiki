Sigma is extensible by plugins. Some plugins are already available in the main repository to read some popular graph file formats, or to run complex layout algorithms, for instance.

## Directory structure

A plugin is usually made of a source code, an example, and some unit tests as follows:

- `examples/plugin-myPlugin.html`
- `plugins/sigma.plugins.myPlugin/sigma.plugins.myPlugin.js`
- `test/unit.plugins.myPlugin.js`

## Getting started

1. Create a new git branch from the `master` branch.
- Go to the `plugins/` directory.
- Create a new directory following the namespace convention (see below).
- Create the main JS file inside this directory named e.g. `sigma.plugins.myPlugin.js` (follow the same convention as above). Name the other files the way you want.
- Add a README.md file, e.g. [plugins/activeState/README.md](https://github.com/Linkurious/sigma.js/blob/linkurious-version/plugins/sigma.plugins.activeState/README.md).
- Add a LICENSE file (see below).

## Example

Add an HTML5 example to demonstrate the use of your plugin as follows:

1. Go to the `examples/` directory.
- Create a new html file named e.g. `plugin-myPlugin.html`. You may start by duplicating the basic.html example.
- Add the plugin files below the `<!-- END SIGMA IMPORTS -->` line.
- Initialize the plugin inside the `<script>` tag. We recommend to declare variables in the **global** scope for developers to play with its methods in the browser console.

## Build

Add the plugin to the Sigma build task by adding the plugin name to Gruntfile.js `plugins` variable. The plugin will be built the next time you run `grunt build`.

:warning: Ensure to add the `'use strict'` statement at the beginning of the plugin. Otherwise, when compiled with other strict mode plugins, the whole minification will output parse errors and the file will be ignored by browsers if non-strict statements are used.

## Test

Sigma.js and its plugins are tested using the [QUnit.js](https://qunitjs.com) framework.

1. Create `test/unit.plugins.myPlugin.js` and write your tests here.
- Edit `test/unit.html` to add `<script src="unit.plugins.myPlugin.js"></script>` to the body.
- Run `grunt test` or open `test/unit.html` in a browser to run all the tests.

## License

The Linkurious team allows two plugin licenses: [MIT](https://github.com/Linkurious/sigma.js/blob/linkurious-version/plugins/sigma.exporters.gexf/LICENSE) and [GNU GPLv3](https://github.com/Linkurious/sigma.js/blob/linkurious-version/plugins/sigma.plugins.activeState/LICENSE). Only Linkurious employees and contractors hired for plugin development are allowed to submit a plugin under the GNU GPLv3 license.

## Namespace

Sigma plugins are namespaced `sigma.plugins` by default, such as `sigma.plugins.animate`. We recommend to use the following convention:

* `sigma.algorithms`: graph algorithms (HITS, shortest path, ...)
* `sigma.exporters`: graph file export
* `sigma.helpers`: utility functions not provided by default Sigma APIs
* `sigma.layout`: layout algorithms
* `sigma.parsers`: graph file import
* `sigma.plugins` (*default*)
* `sigma.renderers`: add new renderers or extend existing renderers