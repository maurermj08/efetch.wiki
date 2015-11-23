# Setup

Make sure Efetch and all of its dependencies are installed. Then start Elasticsearch 2.0+ and optionally Kibana 4.0+.

# Running Efetch

The easiest way to run Efetch is to use the default settings.

`sudo python efetch.py`

The default settings bind Efetch to **localhost** and port **8080**. 

# Parsing an Image

For a single partitioned image use one of the following URLs (changing the path and offset as needed):

`http://localhost:8080/plugins/fa_loader/fa_dfvfs/?image_id=myimage&offset=0&path=/path/to/my/raw_or_eo1/file.E01`

`http://localhost:8080/plugins/fa_loader/fa_tsk/?image_id=myimage&offset=0&path=/media/to/my/raw/file/file.001`

The time to run that plugin will depend on your evidence size and disk speed.

# Analyze

Next, navigate to the following URL to begin a basic analysis:

`http://localhost:8080/plugins/fa_analyze/myimage/0/`


