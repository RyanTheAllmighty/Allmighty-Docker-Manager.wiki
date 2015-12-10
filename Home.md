Allmighty Docker Manager (ADM for short) is a command line application written in NodeJS which manages Docker containers for a set of applications defined by the user.

## Getting started
To get started with using Allmighty Docker Manager see the [Getting Started](getting-started) page.

## Note About Commands
All the commands for this are run through NodeJS with the app.js file.

You run the commands like below:

```
adm <command name> <command option> --<switch> --<argument>=<value>
```

There can be multiple command names as well as command options. More details will be in the sections below.

You may wish to alias this to something to make it less work to write out. But that's completely up to you, and will work either way.

There are commands which will target either a single application/component, or there is a command which will target many or possibly all of the applications/components.

In the cases where more than one application/component is targeted, then the process is run synchronously, meaning one at a time.

If you wish to run things asynchronously, then you can add on the --async argument to the command. For instance:

```
adm build --async
```

## Getting Started
To get started simply make a copy of the settings.json file in the sample directory and save it to a directory you'll run the application from and fill in the details.

Also make sure you've setup your applications and components as needed.

Then to get setup simply run the below command in the directory you saved them to:

```
adm setup
```

This will create the necessary directories in the directory you've specified in the settings.json to be the storage directory.

## Getting Images
There are multiple ways to get the images needed to run things, you can build them manually by running the command:

```
adm build
```

When building you can optionally provide a version to which if provided will set the tag of the resulting image to the version provided. The version will also be added as a build argument (Docker 1.9) so you can access it from your Dockerfile using 'ARG VERSION' if you wish to use it.

```
adm build component --version=1.0.0
```

If no version is provided then it will be tagged as 'latest' and no build arguments will be passed into the Docker build process **UNLESS** there is a utility file (see section below for info) in that components folder with a method called 'getLatestVersion' which returns a promise which resolves to the version number to use as if you'd passed it in. You also cannot specify a version unless you're building only one component.

If you wish to get a list of versions available for a component you can run the build command with the --versions option as per below:

```
adm build component --versions
```

This will list all the versions available for the given component as per what is in the adm-util.js file for the component if it exists.

You can also specify additional tags to give the resulting image with the tag command:

```
adm build component --version 1.2.3 --tag latest --tag 1.2 --tag 1
```

Alternatively you can pull down the images from the set repository (set in the settings.json file) by running:

```
adm pull
```

As with all the above commands, you can add a single applications name to the end of the command to just affect that one application. For instance to build the application called 'test' you'd run:

```
adm build test
```

## Running
To get everything up and running, simply run the below command:

```
adm up
```

To stop the containers you can run the following command to stop the containers:

```
adm down
```

If you wish to restart the containers, simply run:

```
adm restart
```

As with all the above commands, you can add a single applications name to the end of the command to just affect that one application. For instance to restart the application called 'test' you'd run:

```
adm restart test
```

## Monitoring
If you want to see a real time web interface as to what's going on, what processes are consuming the most ram/cpu with alot of details, then you can run the below command, with the optional port to listen for requests on:

```
adm monitor --port=8000
```

The default port for the monitor to run on is 8080 and in the example above we're running it on port 8000. Just pass your web browser to port 8000 of the machine's IP and you'll get into the container's web interface running [cAdvisor](https://github.com/google/cadvisor)

## Environment Variables
There are very few environment variables that ADM takes into consideration, but they are listed below:

### ADM_STORAGE_PATH
This allows you to specify where your application and components folders are, as well as your settings.json. This is useful if you're running the tool from a different directory to where those are stored.

Example:

```
export ADM_STORAGE_PATH=/path/to/folder
```

## Command Line Completion
ADM provides command line completion built into the application.

The command line completion only works with Bash or zsh unix shell's.

To activate command line completion simply type the following:

```
. <(adm completion)
```

If you want to install it so it's always available then you can run one of the following:

```
adm completion >> ~/.bashrc
adm completion >> ~/.zshrc
```

This will add the completion to your .bashrc or .zshrc files.

# Development

## Environment
This application was created, tested and used with NodeJS 4.2.2.

This provides access to use ECMAScript 6. While it should work fine on newer versions of NodeJS, older versions may have issues.

## Testing & Linting
To run this applications tests and linter, simply install Gulp globally with the below command:

```
npm install -g gulp
```

Then run the following command in the directory this repository was cloned into:

```
gulp
```

The gulpfile gives access to a few methods shown below:

- jscs: Runs the JSCS tool to check JS code.
- jshint: Runs the JSHint tool to check JS code.
- test: Runs the mocha tests.
- style: Runs the jscs and jshint tasks to check JS code.
- watch: Runs all 3 main tasks and then watches for file changes to rerun those tasks constantly as files are changed.

By default Gulp is set to run the jscs, jshint and test tasks when no arguments are provided to it.