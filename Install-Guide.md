# Good News!

This guide is current as of 03/15/2016!

# Warning!!!

The current version of Plaso does not support Efetch, so the script below makes some changes to Plaso. Therefore it is recommended to only install Efetch on a test system for now.

Also Efetch was built and tested using Chrome. There are some minor bugs when running in Firefox.

# Prerequisites

Currently Efetch is only supported on Ubuntu 14.04 (Including the SIFT Workstation though I have seen issues with having both Efetch and Timesketch installed but those should be fixed by next release)

You can install Efetch by entering in the following commands. This script assumes that Plaso is installed in the default location '/usr/lib/python2.7/dist-packages/plaso'

```bash
#Install Repo Dependencies
sudo add-apt-repository ppa:gift/stable
sudo apt-get update
sudo apt-get install python-plaso
sudo apt-get install python-dev
sudo apt-get install python-pip
sudo apt-get install default-jre
sudo apt-get install elasticsearch
sudo apt-get install unoconv
sudo update-rc.d elasticsearch defaults
sudo service elasticsearch start

#Install Efetch
wget https://github.com/maurermj08/efetch/archive/master.zip
unzip master.zip
rm master.zip
cd efetch-master
sudo pip install -r requirements.txt


#PLASO FUNCTIONALITY:
sudo cp misc/plaso/events/file_system_events.py /usr/lib/python2.7/dist-packages/plaso/events/.
sudo cp misc/plaso/parsers/filestat.py /usr/lib/python2.7/dist-packages/plaso/parsers/.
sudo cp misc/plaso/output/efetch.py /usr/lib/python2.7/dist-packages/plaso/output/.
sudo cp misc/plaso/cli/helpers/efetch_output.py /usr/lib/python2.7/dist-packages/plaso/cli/helpers/.
echo "from plaso.output import efetch" | sudo tee --append /usr/lib/python2.7/dist-packages/plaso/output/__init__.py
echo "from plaso.cli.helpers import efetch_output" | sudo tee --append /usr/lib/python2.7/dist-packages/plaso/cli/helpers/__init__.py 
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