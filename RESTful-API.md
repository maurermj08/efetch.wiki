# Overview

Currently Efetch does not follow proper RESTful design.

Below is a list of the current resources:
* `/plugins/` - Gets the results of running a plugin on a specific file or set of files (Supports GET only)
* `/resources/` - Gets a specific static resource (Supports GET only)

![](http://i.imgur.com/3POtveC.jpg)

Plugins uses the following variables:
* **image_id** = The unique name to give the image i.e. demo_drive or joes_laptop_drive
* **plugin_name** = The unique lowercase name of a plugin
* **fullpath** = The full path to the file using forward slashes __/__, i.e. /Windows/System32/drivers/etc/hosts

## Plugins

Plugin gets the results of a plugin against a specific file, set of files, and/or a plugin. There is no guarantee that the plugin will work on the provided file(s).

`/plugins/<name>/`
`/plugins/<parent name>/<child plugin>/`
`/plugins/<name>/<image_id>/<offset>/<type[p or i]>/<fullpath or inode>`