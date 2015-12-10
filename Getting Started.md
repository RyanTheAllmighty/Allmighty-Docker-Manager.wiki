This is the getting started guide. This will contain simple steps to get started with Allmighty Docker Manager.

## Installation
This package is meant to be installed globally on your system with NPM:

```
npm install -g allmighty-docker-manager
```

Once installed you'll have access to the `adm` command.

## Configuration
### Directory
In order to use Allmighty Docker Manager you'll need to configure it.

The application expects to be run from a directory where it can find the configuration files it needs. So create a directory where all your configuration files will be stored.

Alternatively you can specify a ADM_STORAGE_PATH environment variable which will be used as the base directory instead:

```
export ADM_STORAGE_PATH=/path/to/folder
```

### settings.json
The settings.json file contains the settings needed to run the application.

The best way to create this file is to make a copy of the sample file provided [here](https://raw.githubusercontent.com/RyanTheAllmighty/Allmighty-Docker-Manager/master/sample/settings.json) and modify it for your needs.

For a full listing of all the settings visit the [settings page](settings).

## Adding applications

## Adding components

## Starting an application
