Note, this guide assumes you have already installed **efetch**, see **[Install Guide](https://github.com/maurermj08/efetch/wiki/Install-Guide)**.


# Running Efetch

The easiest way to run Efetch is to use the default settings. By default, Efetch is set to use *localhost* and port *8080*. In addition, it pulls its plugin config file from */etc/efetch_plugins.yml* and caches its files to */tmp/efetch_cache/*.

```bash
efetch
```

**WARNING:** Efetch currently has no form of authentication or authorization. It is recommended to run Efetch on localhost or to run it in a VM set to a Host Only or NAT network. Because Efetch does not filter what pathspecs it gets, it grants read access to all files read-able by the user that is currently running the process.

Use the *efetch --help* command to see all options:

```
usage: efetch [-h] [-d] [-v] [-a ADDRESS] [-p PORT] [-e ELASTIC] [-c CACHE]
              [-m MAXFILESIZE] [-f PLUGINSFILE]

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           Displays debug messages
  -v, --version         Prints Efetch version
  -a ADDRESS, --address ADDRESS
                        IP address for the Efetch server
  -p PORT, --port PORT  Port for the Efetch server
  -e ELASTIC, --elastic ELASTIC
                        Elasticsearch URL, i.e. localhost:9200
  -c CACHE, --cache CACHE
                        Directory to store cached files
  -m MAXFILESIZE, --maxfilesize MAXFILESIZE
                        Max file size to cache in Megabytes, default 1GB
  -f PLUGINSFILE, --pluginsfile PLUGINSFILE
                        Path to the plugins config file
```

If you navigate to http://localhost:8080 you should see Efetch's homepage.

![efetch_homepage_04beta](https://cloud.githubusercontent.com/assets/13810976/19585147/0f147f2a-9718-11e6-93e5-3838b5e838ab.PNG)
# Browse

Starting with 0.4 Beta, users can now simply browse the file system without a pathspec. Simply press the **browse** button on the home page. To navigate into evidence files including E01 images, RAW images, ZIP files, and VMDKs simply click the evidence icon or the file name.

![efetch_04inception_1](https://cloud.githubusercontent.com/assets/13810976/19585127/e1bb1e08-9717-11e6-8fcf-069be4b4957c.gif)

# Analyze Pathspec

Optionally, you can provide **efetch** a dfVFS pathspec to navigate directly to a file. This feature makes it easy to view files from the popular tool Plaso/Log2timeline. Below is an example pathspec.

```
{"inode": 61, "type_indicator": "TSK", "__type__": "PathSpec", "location": "/Dog Photos/Small/images.jpg", "parent": {"parent": {"type_indicator": "EWF", "__type__": "PathSpec", "parent": {"type_indicator": "OS", "__type__": "PathSpec", "location": "/home/user/Downloads/EfetchTestCase.E01"}}, "__type__": "PathSpec", "start_offset": 376832, "type_indicator": "TSK_PARTITION", "location": "/p1", "part_index": 2}}
```

To analyze Evidence from Efetch's homepage, simply put the *pathspec* into the pathspec text field and press the search icon.

# Link Directly

All Efetch plugins can be accessed directly (without checking for compatibility), see below for the URL format.

```
http://[server address]:[port]/plugins/[plugin name]?pathspec=[path spec]
```

Example:

```
http://localhost:8080/plugins/analyze?pathspec={"inode": 61, "type_indicator": "TSK", "__type__": "PathSpec", "location": "/Dog Photos/Small/images.jpg", "parent": {"parent": {"type_indicator": "EWF", "__type__": "PathSpec", "parent": {"type_indicator": "OS", "__type__": "PathSpec", "location": "/home/user/Downloads/EfetchTestCase.E01"}}, "__type__": "PathSpec", "start_offset": 376832, "type_indicator": "TSK_PARTITION", "location": "/p1", "part_index": 2}}
```

