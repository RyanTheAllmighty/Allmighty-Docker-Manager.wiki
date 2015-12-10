The directories.json file contains an array of different directories that are used globally by your applications/components.

## Path
The path variable for each directory is the path to the directory prepended with the [directories](settings#directories) storage path in the settings.json file.

For instance a path of `/test` will resolve out to `/docker/test` if you have the storage path in the settings.json directories object as `/docker`.

## Description
This is a simple description for the path to give anyone looking at it some context as to what it's for. It has no meaning to the application in any way.

## Using as variables
You can access these directories as variables when working with [volumes](applications#volumes) in your application.json files by using the below syntax:

```
${d:name}
```

Where name is the name of the directory object you wish to get the path for.

## Valid names
Names for directories can only contain letters, numbers (upper and lower case), underscores and dashes.

## Example
The below is an example of what is in the directories.json file as found in the sample [here](https://raw.githubusercontent.com/RyanTheAllmighty/Allmighty-Docker-Manager/master/sample/directories.json).

```js
{
    "test_global": {
        "path": "/test",
        "description": "A globally available directory for your application json files."
    }
}
```

To reference this directory in your application.json volumes section for a layer you'd use the below syntax:

```json
{
    "host": "${d:test_global}",
    "container": "/mnt/path"
}
```