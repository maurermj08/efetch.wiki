# Efetch Plugins

Efetch uses Yet Another Plugin SYstem (YAPSY). Each plugin consists of at least two files; a python file and a YAPSY file. Plugins can be accessed by using the URL "http://[address]:[port]/plugin/[plugin name]/p/[path]/[to]/[file].[extension] or "http://[address]:[port]/plugin/[plugin name]/i/[inode]"

# Plugin Creator

Efetch comes with a plugin template creator in the **misc** folder. The plugin creator will asks a series of questions (i.e. Plugin Name, Display Name, etc) and then create a basic plugin template. In most cases, the plugin template created by the plugin creator should only require the developer to create the Get method.

# YAPSY Plugin File

The YAPSY plugin file contains information about the plugin and its creator. It should be named [PLUGIN NAME].yapsy-plugin. The format is shown below.
```
[Core]
Name = fa_strings
Module = fa_strings

[Documentation]
Author = Michael Maurer
Version = 0.1
Website = http://diftdisk.blogspot.com
Description = Lists strings in a file
Copyright = 2015
```

#Python File

The Python file contains all the actual code. Below are the primary methods.

##Check
The Check method tells Efetch if it applies to a specific file or folder. Check takes the following parameters curr_file, path_on_disk, mimetype, and size. Common checks include checking if a file or folder was passed, that the file is under a specific size, and/or the file has a specific mimetype.

```python
return curr_file['file_type'] == 'regular'
```

```python
return size < 1000000 #In Bytes
```

```python
allowed = [ 'image/jpeg', 'image/png']
return mimetype in allowed
```

##Get
The Get method returns the desired output of the plugin, most likely in a way a web browser can interpret. Therefore Get is the primary method for the plugin and will probably contain a majority of the actual code. For example, if the plugin is designed to return a list of strings in a file, the Get method will open the provided file and return all the Strings in a file in an HTML frame. Below is a very simple Get method from a plugin that runs the bash command 'pdfinfo' against the provided file and returns HTML.

```python
def get(self, curr_file, database, path_on_disk, mimetype, size, address, port, request_query):
    """Returns the result of this plugin to be displayed in a browser"""
    process = os.popen('pdfinfo ' + path_on_disk)
    pdfinfo = process.read()
    process.close()
    return '<xmp style="white-space: pre-wrap;">' + pdfinfo + '</xmp>'
```

##Popularity
The Popularity method is used by Efetch to order the listing of plugins. Popularity returns a value from 0 through 10. The higher the plugin value, the higher it appears on the listing of plugins. For most plugins, the default value of 5 is recommended. The value 0 is reserved for hidden plugins that will not be displayed in the listing. Hidden plugins are useful when making advance plugins that may require multiple URLs, i.e. AJAX.

##Display Name
The Display Name method simply returns the name of the plugin that will be displayed in the plugin list. Note, that the display name does not need to be the same as the plugin name that appears in the URL. This feature is important for plugin names must be unique, but display names do not. For example, both an image preview plugin and a pdf preview plugin can have the same display name "Preview".

##Template
Below is a template of a Plugin python file.

```Python
"""
%{description}
"""

from yapsy.IPlugin import IPlugin
%{imports}

class %{cname}(IPlugin):

    def __init__(self):
        IPlugin.__init__(self)

    def activate(self):
        IPlugin.activate(self)
        return

    def deactivate(self):
        IPlugin.deactivate(self)
        return

    def display_name(self):
        """Returns the name displayed in the webview"""
        return "%{display}"

    def check(self, curr_file, path_on_disk, mimetype, size):
        """Checks if the file is compatable with this plugin"""
       return %{check}

    def mimetype(self, mimetype):
        """Returns the mimetype of this plugins get command"""
        return "text/plain"

    def popularity(self):
        """Returns the popularity which is used to order the apps from 1 (low) to 10 (high), default is 5"""
        return %{popularity}

    def get(self, curr_file, database, path_on_disk, mimetype, size, address, port, request_query):
        """Returns the result of this plugin to be displayed in a browser"""
        return %{get}
```