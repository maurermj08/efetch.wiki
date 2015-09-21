# Efetch Plugins

Efetch uses Yet Another Plugin SYstem (YAPSY). Each plugin consists of at least two files; a python file and a YAPSY file. 

# YAPSY Plugin File

The YAPSY plugin file contains information about the plugin and its creator. It should be named [PLUGIN NAME].yapsy-plugin. The format is shown below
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
