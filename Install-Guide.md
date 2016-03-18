# 0.2.0 Alpha

This guide is for 0.2.0 Alpha, the first public "stable" branch of Efetch!

### Warning!!!

The current version of Plaso does not support Efetch, so the script below makes some changes to Plaso. Therefore it is recommended to only install Efetch on a test system for now. Efetch has only tested on Ubuntu 14.04. Also Efetch was built and tested using Chrome. There are some minor bugs when running in Firefox.

# Prerequisites

Currently Efetch is only supported on Ubuntu 14.04 (Including the SIFT)

You can install Efetch by entering in the following commands. This script assumes that Plaso is installed in the default location '/usr/lib/python2.7/dist-packages/plaso'

# Install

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

The installation is successfuly if you can navigate to localhost:8080 and see the case management page (image below). Now you can continue on to the **[Quick Start](https://github.com/maurermj08/efetch/wiki/Quick Start)** guide! 

![case_management](https://cloud.githubusercontent.com/assets/13810976/13866678/68be9cd4-ec8e-11e5-91a3-dfa7338ba97b.PNG)
