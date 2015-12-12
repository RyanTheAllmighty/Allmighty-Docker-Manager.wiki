Allmighty Docker Manager stores it's settings needed to operate correctly in a settings.json file.

The settings.json file contains various different settings all listed below.

## dockerSocket
This is a string value which points to where the docker.sock file is on your system.

```js
"dockerSocket": "/var/run/docker.sock"
```

This is one of two methods that Allmighty Docker Manager uses to connect to Docker. If you wish to use a HTTP connection instead with certificates (such as that used by Docker Machine) then see [below](#dockerHttp).

## dockerHttp
This is an object which provides configuration on how and where to connect to the Docker HTTP server (such as when using Docker Machine).

```js
"dockerHttp": {
    "host": "192.168.1.10", // The hostname/IP to connect to
    "port": 2375, // The port to connect to
    "ca": "/var/docker/ca.pem", // The path to the ca.pem file
    "cert": "/var/docker/cert.pem", // The path to the cert.pem file
    "key": "/var/docker/key.pem" // The path to the key.pem file
}
```

This is one of two methods that Allmighty Docker Manager uses to connect to Docker. If you wish to use a socket connection instead then see [above](#dockerSocket).

## repositoryAuth
This is an object which provides configuration on the Docker repository/registry you wish to connect to for the pull/push commands as well as when tagging components for the build command.

```js
"repositoryAuth": {
    "username": "Username", // The username for the repository/registry
    "password": "Password", // The password for your account on the repository/registry
    "email": "my@email.com", // The email for your account on the repository/registry
    "serveraddress": "https://index.docker.io/v1/" // The address of the repository/registry
}
```

## dns
This is an array of DNS servers to use in all of your Docker containers that are start up with Allmighty Docker Manager.

```js
"dns": [
    "8.8.8.8",
    "8.8.4.4"
]
```

The above example uses [Google's DNS](https://developers.google.com/speed/public-dns/).

## directories
This is an object which contains the paths to the important directories needed for Allmighty Docker Manager.

The storage directory is used to store all the files and is also used as a bash path for any directories defined in your [application.json](applications) or [directories.json](directories) files.

```js
"directories": {
    "storage": "/var/lib/adm/"
}
```

## logging
This is an object which contains settings for the logging portion of Allmighty Docker Manager.

The level attribute determines the level of logging to show when interacting with Allmighty Docker Manager via the `adm` command on the command line. It should be set to `info` whenever possible and to `debug` when working with the source code or wanting to get more debugging information back.

You can also provide a debugLevel property which is an integer between 1 and 5 which controls the verboseness of the debug logging that is logged. More information can be found out about it [here](developers#Debug-logging).

```js
"logging": {
     "level": "info",
     "debugLevel": 1
 }
```