Applications are defined as folders inside the applications folder and are composed as an application.json file.

Each application represents a single application (be it a website, monitoring solution or other) that is to be run with Docker.

Each application contains one or more components which are explained more [here](components).

An application is saved as an application.json file within the applications named directory. For instance for a application for the website 'www.baloonsaredeadly.com' could be stored in applications/balloonsaredeadly/application.json.

## adm-util.js
An optional file called `adm-util.js` can be provided in the directory of your application which can provide a few convenience methods used when interacting with the application.

The file should simply export methods you need to be available. A sample is included below with information about the methods.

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
         * This runs before starting the application and is run before any container is created or brung up.
         *
         * @param {Object} options - This is an object of options passed from the command line
         * @param {Application} application - This is the application that is being brought online
         * @param {Object} [modules] - This is an object of the requested required in modules (if any)
         * @returns {Promise} - Resolves when done. A reject will stop the application from coming up
         */
        preUp: function (options, application, modules) {
            return new Promise(function (resolve, reject) {
                resolve();
            });
        },
        /**
         * This runs before stopping the application and is run before any container is brung down.
         *
         * @param {Object} options - This is an object of options passed from the command line
         * @param {Application} application - This is the application that is being brought online
         * @param {Object} [modules] - This is an object of the requested required in modules (if any)
         * @returns {Promise} - Resolves when done. A reject will stop the application from coming down
         */
        preDown: function (options, application, modules) {
            return new Promise(function (resolve, reject) {
                resolve();
            });
        }
    };
})();
```