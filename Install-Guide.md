# 0.2.0 Alpha

This guide is for 0.2.0 Alpha, the first public "stable" branch of Efetch! Feel free to post any issues you find in this branch! 

# Warning!!!

The current version of Plaso does not support Efetch, so the script below makes some changes to Plaso. Therefore it is recommended to only install Efetch on a test system for now.

Only tested on Ubuntu 14.04.

Also Efetch was built and tested using Chrome. There are some minor bugs when running in Firefox.

# Prerequisites

Currently Efetch is only supported on Ubuntu 14.04 (Including the SIFT)

You can install Efetch by entering in the following commands. This script assumes that Plaso is installed in the default location '/usr/lib/python2.7/dist-packages/plaso'

```bash
#Install Efetch
wget https://github.com/maurermj08/efetch/archive/0.2.0-alpha.zip
unzip 0.2.0-alpha.zip
cd efetch-*
sudo ./install.sh
```

To start Efetch run

```bash
python efetch.py 
```

You can now add evidence to Efetch using plaso! YAY!
```bash
log2timeline.py ~/test.plaso ~/EfetchTestCase.E01 --single_process
psort.py -o efetch test.plaso
```