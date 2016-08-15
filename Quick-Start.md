# Install

Please follow the install guide **[Install Guide](https://github.com/maurermj08/efetch/wiki/Install-Guide)**.


# Running Efetch

The easiest way to run Efetch is to use the default settings. By default, Efetch is set to use *localhost* and port *8080*. In addition, it pulls its plugin config file from */etc/efetch_plugins.yml* and caches its files to */tmp/efetch_cache/*.

```bash
efetch
```

Use the *efetch --help* command to see all options:

```
$efetch --help
usage: efetch [-h] [-d] [-a ADDRESS] [-p PORT] [-e ELASTIC] [-c CACHE]
              [-m MAXFILESIZE] [-f PLUGINSFILE]

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           Displays debug messages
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

![efetch_homepage](https://cloud.githubusercontent.com/assets/13810976/17653405/26d5ed9a-6263-11e6-9098-7b85add02106.PNG)


# Analyze Pathspec

Efetch requires a dfVFS pathspec. The most popular tool to use dfVFS is Plaso/Log2timeline. Below is an example pathspec.

```
{"inode": 61, "type_indicator": "TSK", "__type__": "PathSpec", "location": "/Dog Photos/Small/images.jpg", "parent": {"parent": {"type_indicator": "EWF", "__type__": "PathSpec", "parent": {"type_indicator": "OS", "__type__": "PathSpec", "location": "/home/user/Downloads/EfetchTestCase.E01"}}, "__type__": "PathSpec", "start_offset": 376832, "type_indicator": "TSK_PARTITION", "location": "/p1", "part_index": 2}}
```

To analyze Evidence from Efetch's homepage, simply put the *pathspec* into the pathspec text field.

![efetch_enter_pathspec](https://cloud.githubusercontent.com/assets/13810976/17653510/afd308d4-6264-11e6-8e0c-0b75e34c7744.PNG)

Pressing the analyze button opens the file using the analyze plugin.

![efetch_analze_output](https://cloud.githubusercontent.com/assets/13810976/17653514/b26fd28e-6264-11e6-8bec-4b843d941113.PNG)

# Link Directly

All Efetch plugins can be accessed directly (without checking for compatibility), see below for the URL format.

```
http://[server address]:[port]/plugins/[plugin name]?pathspec=[path spec]
```

Example:

```
http://localhost:8080/plugins/analyze?pathspec={"inode": 61, "type_indicator": "TSK", "__type__": "PathSpec", "location": "/Dog Photos/Small/images.jpg", "parent": {"parent": {"type_indicator": "EWF", "__type__": "PathSpec", "parent": {"type_indicator": "OS", "__type__": "PathSpec", "location": "/home/user/Downloads/EfetchTestCase.E01"}}, "__type__": "PathSpec", "start_offset": 376832, "type_indicator": "TSK_PARTITION", "location": "/p1", "part_index": 2}}
```

