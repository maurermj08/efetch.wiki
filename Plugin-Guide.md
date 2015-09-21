# Efetch Plugins

Efetch uses Yet Another Plugin SYstem (YAPSY). Each plugin consists of at least two files; a python file and a YAPSY file. 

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

## Check
The check method tells Efetch if it applies to a specific file or folder. Check takes the following parameters curr_file, path_on_disk, mimetype, and size. Common checks include checking if a file or folder was passed, that the file is under a specific size, and/or the file has a specific mimetype.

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