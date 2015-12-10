This is a listing of all the commands available in Allmighty Docker Manager.

## Commands
- [Build](#build-top)

## Note About Commands
All the commands for this are run through NodeJS with the global adm executable provided by NPM.

You run the commands like below:

```
adm <command name> <command option/s> --<switch> --<argument>=<value> --<argument> <value>
```

There can be multiple command names as well as command options. More details will be in the sections below.

You may wish to alias this to something to make it less work to write out. But that's completely up to you, and will work either way.

There are commands which will target either a single application/component, or there is a command which will target many or possibly all of the applications/components.

In the cases where more than one application/component is targeted, then the process is run synchronously, meaning one at a time.

If you wish to run things asynchronously, then you can add on the --async argument to the command. For instance:

```
adm build --async
```

## Build <sup><sup><sub>[Top](#commands)</sub></sup></sup>
The build command will build the given component/s.

### Options

#### --noCache
This will stop the build process from using cached layers to build the image.

#### --version
This will allow you to specify the version of this component to build.

The build process will be passed this version as a 'VERSION' argument that you can use in your Dockerfile. More details on that [here](Components#Versioning).

The final image will be tagged with this version number

#### --versions
This will list all the versions available for the given component if there is a 'adm-util.js' file in the components folder with a 'getAvailableVersions' method exposed. More details can be found about this [here](Componeonts#adm-utiljs).

#### --n
This will limit the number of versions to show when using the --versions option mentioned above.

#### --tag
This will give the final image one or more tags.

By default the final image will be given a tag with the passed in version (if provided) but you can also specify as many extra tags as you want here, including latest.

### Examples
Here are some common examples of the use of the build command:

```
adm build component-name --versions -n 10

adm build component-name --version 1.0.0 --tag 1.0 --tag 1 --tag latest --noCache
```