1. `npm install --only=dev`
  * installs testing dependencies
2. `npm run-script lint`
  * lints the `src/` and `test/` folders
3. `npm test`
  * runs Mocha unit tests

Tests are written with [Mocha](https://mochajs.org/) and [expect](https://github.com/mjackson/expect).

For now only the helper libraries are tested; I don't really know how to approach testing the UI and Pebble.js things.