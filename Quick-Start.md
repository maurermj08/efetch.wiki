# Install

Please follow the install guide **[Install Guide](https://github.com/maurermj08/efetch/wiki/Install-Guide)**.

# Running Efetch

The easiest way to run Efetch is to use the default settings.

`sudo python efetch.py`

The default settings bind Efetch to **localhost** and port **8080**. 

# Parsing an Image

##Plaso/Log2timeline

Add evidence using Plaso/Log2timeline:

psort.py -o efetch some_plaso_file.plaso

Please note that you must create a new .plaso file after installing Efetch, for Efetch requires a change to the file_stat plugin to work! This will be fixed in the next release of Plaso! 

# Analyze

After adding the evidence you need complete the following steps be begin analysis.

1. Next, navigate to the following URL to begin a basic analysis:
`http://localhost:8080`
2. Create a case
3. Open the case
4. Select add existing evidence (All evidence added using psort.py should appear here!)


