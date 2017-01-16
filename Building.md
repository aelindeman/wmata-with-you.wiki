## With CloudPebble

While CloudPebble still works:

1. Clone this repo into CloudPebble
2. Click *Build*
3. Download the `.pbw` to your phone and install it through the Pebble app

## Without CloudPebble

Contingency plan for when Fitbit inevitably shuts down CloudPebble:

1. Install [version 4.2.1 of pebble-tool](https://github.com/pebble/pebble-tool/releases/tag/v4.2.1)
  * Do not use any newer version of pebble-tool - it will refuse to build a pebble.js project
2. Install the Pebble SDK
  * pebble-tool 4.2.1 might not be able to install a version newer than 3.14, YMMV
  * Hopefully the servers from which the SDK is retrieved don't ever go down...
3. (optional) Run `npm install --only=dev` and `npm test` if you modified any code and want to test stuff
3. Copy in your WMATA API key into `src/urls.js`
  * **You will need your own key from <http://developer.wmata.com/>**
4. Clone down [pebble.js](https://github.com/pebble/pebblejs) into a subfolder in the WMATA With You working directory
5. Merge WMATA With You into pebble.js:

   ```
   mkdir -p src/js/
   mv src/*.js src/js/
   cp -a -n pebblejs/{resources,src,waftools,wscript} .
   ```

6. Run `pebble build`
7. Copy `build/wmata-with-you.pbw` to your phone and install it through the Pebble app
  * You may need to allow Pebble to install software from unverified sources