# How to create an efetch DPKG

Navigate to the root directory of efetch and run the following command:

```
sudo python setup.py --command-packages=stdeb.command bdist_deb
``` 

This method requires [stdeb](https://pypi.python.org/pypi/stdeb/0.8.5).

To edit the configuration change the setup.py and the stdeb.cfg files, also make sure the MANIFEST.in is correct.
