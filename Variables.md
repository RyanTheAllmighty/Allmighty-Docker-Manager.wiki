The variables.json file contains an object with difference variables to be made available to your applications when running them.

## Using as variables
You can access these variables when working with [environment variables](applications#environment) and [images](applications#image) in your application.json files by using the below syntax:

```
${v:name}
```

Where name is the name of the variable you wish to get the value for.

## Valid names
Names for variables can only contain letters, numbers (upper and lower case), underscores and dashes.

## Example
The below is an example of what is in the variables.json file as found in the sample [here](https://raw.githubusercontent.com/RyanTheAllmighty/Allmighty-Docker-Manager/master/sample/variables.json).

```js
{
    "repositoryURL": "Username"
}
```

To reference this variable in your application.json image value for a layer you'd use the below syntax:

```json
{
    "image": "${v:repositoryURL}/my-image:4.0.0"
}
```