# Plugins

The developers of Efetch believe it is very important that plugins are easy to create. Starting with version 0.3.0, Efetch has two types of plugins. Efetch has standard python plugins. These plugins are deployed by putting the plugin in the **plugins** directory and restarting Efetch. The second type of plugins are easily created by editing the Efetch plugin configuration YAML file. Efetch will automatically detect any changes to the plugin configuration file.

Despite Efetch being in an Beta state, the **plugins are quite stable!** Therefore build on!

# YAML Plugin

YAML plugins are generally used to create simple plugins that run a command line tool against and file and print the output. To add a new YAML plugin simply edit the plugin configuration file (/etc/efetch_plugins.yml). Below is a simple example of a ClamAV plugin.

```
clamscan:
    name: Clam Scan
    os: [ 'linux' ]
    command: "clamscan '{{ file_cache_path }}'
```

There are quite a few options that can be given to YAML plugins, below is a more complex example of the office plugin.

```
office:
       name: "Adv. Preview"
       description: List the strings   # Optional
       cache: True                     # Defaults to True, so not necessary
       popularity: 2                   # Defaults to 5, changes list order, 0 is hidden
       os:                             # Defaults to all, list of supported operating systems (Windows and Linux)
           - linux
       mimetypes:                      # Defaults to all, list of supported mimetypes
			- application/mspowerpoint
			- application/vnd.ms-works
           ...
           - text/rtf
       extensions:                     # Defaults to all, list of supported file extensions
           - ppt
           - pptx
           ...
           - docx
       command: "unoconv -f pdf -o '{{ file_cache_path }}.pdf' '{{ file_cache_path }}' "
		file: "{{ file_cache_path }}.pdf"
```

# Python Plugin

## Designing a Python Plugin

The first step in creating a plugin is knowing what plugin you want to create. The majority of plugins created will be child plugins that target a specific type of file, i.e. executables, office documents, images etc. The easiest plugins to create are ones that already have a Python library. If you decided to create a plugin that does not already have a library it would be best to create a generic Python library first and then use it to make the plugin. It is best to create a plugin that simply prints the results as strings in an <xmp> wrapper. Then you can go back and clean it up with some java-script. If you would like to create a parent plugin, than it is highly recommended to have a decent amount of knowledge about java-script. 

## Plugin Generating Script

There is a plugin generating script in the **misc **folder of Efetch. Use this command to run the script:

```bash
python create_plugin.py
```

The plugin will ask a series of questions. Below is a description of each.
* Plugin Name: This should be a unique string that will show up in the URL. It should be all lower case and start with a 2-3 letter prefix. The prefix should be somewhat unique like the developers initials. The prefix is then followed by an underscore and a one or two word description of the plugin. Examples include 'fa_strings', 'fa_filebrowser', and 'fa_timeline'. 
* **Display Name:** This is the name that can be displayed to the user to describe the plugin. Examples include 'Strings', 'File Browser', and 'Log2timeline'.
* **Your Name:** You got this!
* **Description:** A short one line description of what the plugin does. Examples include 'Gets the strings from a file' and 'Shows a timeline in a list view'.
* **Popularity:** The popularity is a value 0-10 that is used to determine order child plugins when they are displayed. High numbers appear first. The general rule is preview plugins should be given a high number 10-7 and common plugins like Strings/Hex should be given a low number. If you are unsure just use 5. If the plugin is suppose to be hidden use 0. 
* **Import:** This is where you can put the python imports of your plugin. You can always go back and add them later. 
* **Evidence Type:** This is a list of options that you use to tell Efetch what type of evidence your plugin works against. For instance if you plugin works on files under 1 MB then you would specify the File Type as a 'File' and the Size as under 1048576. Most plugins will generally work on specific Mimetypes. For instance PDF files would be application/pdf. This section can always be added later.

Once you are done there will be a functional template for your plugin. It will consist of two files [PluginName].py and [PluginName].yapsy-plugin. It is recommended to create a folder under plugins with your plugin name, efetch/plugins/[PluginName], and to place these two files in that folder.

## Plugin Layout

There are 6 functions in an Efetch plugin.

**init**: This simply initializes the default variables. If you need to change the display name, popularity, if the plugin is a parent, and if this plugin requires caching do it here. 

**activate**: This function is required and should not be changed.

**deactivate**: This function is required and should not be changed.

**check**: This function is the second most important. It should return a simple Boolean value of if the given evidence is supported by your plugin. For more information on the Evidence variable see **[Database](https://github.com/maurermj08/efetch/wiki/Database)**.

**mimetype**: This function is currently not used and can be ignored for now. It is recommended to return the mimetype of the value that the **get** function returns.

**get**: This is the most important function. It is the location for all the login in a plugin. The easiest way to use the get method is to open the file using the OS library and pass the file to another library that provides the results. The PDF info plugin is a great example a simple plugin. See below.

### Example fa_pdfinfo.py

This plugin was created using the create plugin script and about 5 lines of python.

```Python
"""
Prints the metadata of a PDF file
"""

from yapsy.IPlugin import IPlugin
import os


class FaPdfinfo(IPlugin):
    def __init__(self):
        self.display_name = 'PDF Info'
        self.popularity = 5
        self.cache = True
        IPlugin.__init__(self)

    def activate(self):
        IPlugin.activate(self)
        return

    def deactivate(self):
        IPlugin.deactivate(self)
        return

    def check(self, evidence, path_on_disk):
        """Checks if the file is compatable with this plugin"""
        allowed = ['application/pdf']
        return evidence['meta_type'] == 'File' and str(evidence['mimetype']).lower() in allowed

    def mimetype(self, mimetype):
        """Returns the mimetype of this plugins get command"""
        return "text/plain"

    def get(self, evidence, helper, path_on_disk, request, children):
        """Returns the result of this plugin to be displayed in a browser"""
        process = os.popen('pdfinfo ' + path_on_disk)
        pdfinfo = process.read()
        process.close()
        return '<xmp style="white-space: pre-wrap;">' + pdfinfo + '</xmp>'
```
 