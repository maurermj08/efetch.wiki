Welcome to the Evidence Fetcher (efetch) wiki! 

![](http://cdn.meme.am/instances/400x/15720379.jpg)

##Usuage
`usage: efetch.py [-h] [-a ADDRESS] [-p PORT] [-o DIR ] [-s SIZE] [-d] [-D DATABASE] [-m maxfilesize]`

`efetch is a simple webserver that can return files and thumbnails from an image.`
`!!!WARNING!!! there are major known security issues if this is run as root and externally facing!`

`optional arguments:`
  `-h, --help         shows this help message and exits`
  `-a, --address      sets the IP address or hostname this server runs on, defaults to localhost`
  `-p, --port         sets the port this server runs on, defaults to 8080`
  `-o, --output       directory to store output files`
  `-s, --size         the max size of cache storage, defaults to 1GB [NOT IMPLEMENTED]`
  `-d, --debug        displays debug output`
  `-D, --database     use an existing database file`
