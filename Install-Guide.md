# WARNING THIS PAGE IS UNDER CONSTRUCTION

# Quick Install

The quick install should work on Ubuntu 14.04 (Including SIFT). This script will add the SIFT and GIFT repositories and install all **efetch** dependencies.

Fastest:
```bash
wget --quiet -O - https://git.io/vPFgD | sudo bash -s
```

Fast:
```bash
#Install Efetch
wget https://github.com/maurermj08/efetch/archive/0.4.0-beta.zip
unzip 0.4.0-beta.zip
cd efetch-*
sudo ./install.sh
```

# Prerequisites

Currently Efetch is only supported on Ubuntu 14.04 (Including SIFT). Efetch works with Chrome and Firefox 39+. Efetch depends on the following libraries:
* python
* plaso
* setuptools (>=28.5.0)
* pip
* libpff
* zlib
* libjpeg
* libtff
    
On Ubuntu 14.04 these packages can be installed using the following command:

```bash
sudo add-apt-repository -y ppa:gift/stable
sudo add-apt-repository -y ppa:sift/stable
sudo apt-get update
sudo apt-get install python-plaso python-dev python-setuptools unoconv libpff libpff-python zlib1g-dev libjpeg-dev libtiff5-dev python-pip
sudo pip install setuptools -U
```

# Regular Install

Once all **efetch** dependencies are met, **efetch** can be installed by using the **setup.py** file.

```bash
#Install Efetch
sudo python setup.py install
```

To start Efetch simply run

```bash
efetch 
```

**WARNING:** Efetch currently has no form of authentication or authorization. It is recommended to run Efetch on localhost or to run it in a VM set to a Host Only or NAT network. Because Efetch does not filter what pathspecs it gets, it grants read access to all files read-able by the user that is currently running the process.

The installation is successful, you can navigate to localhost:8080 and see the case homepage (image below). Now you can continue on to the **[Quick Start](https://github.com/maurermj08/efetch/wiki/Quick Start)** guide! 

![efetch_homepage](https://cloud.githubusercontent.com/assets/13810976/19585147/0f147f2a-9718-11e6-93e5-3838b5e838ab.PNG)
