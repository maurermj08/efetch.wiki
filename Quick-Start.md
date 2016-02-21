# Setup

Make sure Efetch and all of its dependencies are installed. Then start Elasticsearch 2.0+ and optionally Kibana 4.0+.

# Running Efetch

The easiest way to run Efetch is to use the default settings.

`sudo python efetch.py`

The default settings bind Efetch to **localhost** and port **8080**. 

# Parsing an Image

##Plaso/Log2timeline

Export using Plaso/Log2timeline. This method will be preferred. [Requires manually adding Efetch output module]:

psort.py -o efetch some_plaso_file.plaso 

##AddEvidence.py

Use the addevidence.py file found in the misc folder of Efetch.

# Analyze

After adding the evidence you need complete the following steps be begin analysis.

1. Next, navigate to the following URL to begin a basic analysis:
`http://localhost:8080`
2. Create a case
3. Open the case
4. Select add existing evidence


