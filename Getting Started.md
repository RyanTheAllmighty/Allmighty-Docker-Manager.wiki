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

For a full listing of all the settings visit the [Settings](settings) page.

## directories.json
The directories.json file contains a list of all the base directories Allmighty Docker Manager will use and substitute from variables in your application.json files.

The best way to create this file is to make a copy of the sample file provided [here](https://raw.githubusercontent.com/RyanTheAllmighty/Allmighty-Docker-Manager/master/sample/directories.json) and modify it for your needs.

For a full listing of all the settings visit the [Directories](directories) page.

## variables.json
The variables.json file contains a list of all the variables to substitute from in your application.json files. Things such as commonly used, but can change, values such as repository urls.

The best way to create this file is to make a copy of the sample file provided [here](https://raw.githubusercontent.com/RyanTheAllmighty/Allmighty-Docker-Manager/master/sample/variables.json) and modify it for your needs.

For a full listing of all the settings visit the [Variables](variables) page.

## Adding applications
Now you're read to add in your first application.

The simple way to define what an application is a single website. You might have a PHP website running nginx as the web server, PHP 7 as the interpreter and an instance of Redis for caching.

Lets say this website is called My Awesome Service.

So in your [base directory](#Directory) create a folder called `MyAwesomeService` and inside create an application.json file.

The best way to create this file is to make a copy of the sample file provided [here](https://raw.githubusercontent.com/RyanTheAllmighty/Allmighty-Docker-Manager/master/sample/applications/application/application.json) and modify it for your needs.

For a full listing of all the things you can put in your application.json visit the [Application](application) page.

## Adding components
Once you have an application defined, you may or may not want to have Allmighty Docker Manager manage your components also. This part is completely optional and will work without having any components.

If you have a component simply create a folder for it in your [base directory](#Directory) and pop in all your files including a Dockerfile to build.

When you're ready to build the component just run the following:

```
adm build component-name
```

For more details about the build command and all it's options see the [Commands](commands#build) page.

## Creating the directories
When you've finished creating all your applications and want to get going, you should setup the directories needed by those applications first.

Once the following command is run, the directories you've specified in your application.json file as well as the main directories.json file will be created if they don't exist.

```
adm setup
```

This is a good step to run after making a new application so the necessary folders can be made before starting the applications up.

## Starting an application
To start up your application you've created you can run the following:

```
adm up application-name
```

Then to bring it down:

```
adm down application-name
```

You can also restart your application:

```
adm restart application-name
```

If you don't provide a name of an application when running any of the up, down or restart commands, it will run the action on all the applications you've defined.

For more details on the commands and their options see the [up](commands#up), [down](commands#down) and [restart](commands#restart) pages on the wiki.

## Monitoring
If you want to see a real time web interface as to what's going on, what processes are consuming the most ram/cpu with alot of details, then you can run the below command, with the optional port to listen for requests on:

```
adm monitor --port=8000
```

The default port for the monitor to run on is 8080 and in the example above we're running it on port 8000. Just pass your web browser to port 8000 of the machine's IP and you'll get into the container's web interface running [cAdvisor](https://github.com/google/cadvisor).

For more details about the monitor command and all it's options see the [Commands](commands#monitor) page.

## Command line completion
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

For more details about the completion command and all it's options see the [Commands](commands#completion) page.