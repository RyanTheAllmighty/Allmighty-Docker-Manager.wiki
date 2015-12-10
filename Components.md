Components are defined in the components folder and are nothing more than simple Docker build folders.

For instance if you have a component for PHP, simply make a folder in the components directory called PHP and pop your Dockerfile in that directory and anything else needed to build the image.

While they function no different than a standard Docker build, Allmighty Docker Manager adds in some additional things that can be done with Docker builds described below.

## Versioning
When building components with the `adm build` command, versions can be passed to it using the `--version` option (`--version 1.0.0`) or can be left off and a version can be specified via the [adm-util.js](#adm-util.js) file mentioned more below.

When a version is passed in via the option or retrieved via the adm-util.js file, that version number will be available in the Docker file with `ARG VERSION` explained on the [Docker docs](http://docs.docker.com/engine/reference/builder/#arg).

## adm-util.js
An optional file called `adm-util.js` can be provided in the directory of your component which can provide a few convenience methods used when building the component.

The file should simply export methods you need to be available. A sample is included below with more information about the methods:

```js
(function () {
    'use strict';

    module.exports = {
        /**
         * An array of modules we want to be passed. These can take the form of a simple string or an object with the key being the name to export it as.
         *
         * For instance {_: 'lodash'} will provide a modules._ with the required module called lodash.
         */
        modules: ['request', {_: 'lodash'}],
        /**
         * This gets the latest version of this component for use in the build process as a VERSION build argument and also as the tag.
         *
         * @param {Object} options - This is an object of options passed from the command line
         * @param {Object} [modules] - This is an object of the requested required in modules (if any)
         * @returns {Promise} - Resolves with a String version else will reject with an Error object
         */
        getLatestVersion: function (options, modules) {
            return new Promise(function (resolve, reject) {
                return resolve('1.2.3');
            });
        },
         /**
          * This gets an array of all the available versions of this component.
          *
          * @param {Object} options - This is an object of options passed from the command line
          * @param {Object} [modules] - This is an object of the requested required in modules (if any)
          * @returns {Promise} - Resolves with a String version else will reject with an Error object
          */
         getAvailableVersions: function (options, modules) {
             return new Promise(function (resolve, reject) {
                return resolve(['1.2.3', '1.2.4']);
             });
         }
    };
})();
```