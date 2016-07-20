## uMaster's PC client allows users to plug in their own activities

**Note:** This will be refactored in [v0.0.4-alpha](https://github.com/razvanilin/umaster-client/milestone/3)

### Write a script

Write an `.sh` or `.bat` script, save it and copy the file. It doesn't matter what the script does, uMaster can run it as long as it's a valid script (the syntax is correct and the OS can run it). To verify it works try running it in the terminal/cmd first. If you want to code complex scripts, you can use variables and then configure the uMaster script settings file accordingly (see below).

### The local script folder

Copy your script to the scripts uMaster scripts folder

* Windows

`Users\<username>\AppData\uMaster\scripts`

* OS X

`/Library/Application Support/uMaster/scripts`

### Configuring uMaster to use your new script

Locate the `scriptsConf<platform>.json` file in the paths described in the section above and edit it.

Currently you might see something like this:

```
[{
  "script_id":"openApp",
  "name":"Open Application",
  "script_file":"openApp.sh",
  "args": [{
      "type":"file",
      "label":"Select an application to run",
      "placeholder":"",
      "active": true
  }]
}, {
  "script_id":"openUrl",
  "name":"Open URL",
  "script_file":"openApp.sh",
  "args": [{
    "type":"text",
    "label":"Enter URL",
    "placeholder":"http://google.com",
    "active": true
  }]
}, {
  "script_id":"lock",
  "name":"Lock PC",
  "script_file":"lock.sh",
  "args": [{
    "active": false
  }]
}]
```

Add your script configuration in the config file:

* `script_id`: This is a necessary field and it has to be unique
* `name`: This is a human friendly name of the activity which will be displayed in the uMaster app
* `script_file`: The name of the script used by the new activity (the name of your new script)
* `args`: If your script is using arguments, you must declare them here
 * `type`: The type of the html field to be used in the uMaster app (currently supporting `text`, `file` and `range`)
 * `label`: A user friendly label that will describe the html input
 * `placeholder`: If you want a placeholder to be displayed in the input field
 * `active`: Whether the argument is displayed in the interface or not

After saving the file, run uMaster and you should see the new activity displayed in the drop-down menu when creating a new activity.
