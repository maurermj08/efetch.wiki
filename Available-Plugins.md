#Plugins

The majority of Efetch's functionality comes from plugins. Efetch 0.3.0 Beta has two types of plugins, python plugins and YAML plugins. Python plugins are generally more complex plugins. Adding a new python plugin requires restarting Efetch. The YAML plugins are quickly created plugins by editing the Efetch plugin config file. Efetch will automatically check for updates to this file.

##Python Plugin

| Plugin        | Name           | Description                                     | Requirements                        |
| ------------- |:--------------:|:-----------------------------------------------:|:-----------------------------------:|
|  fa_analyze   | Analyze        |  Basic UI for browsing and analyzing files      | None                                |
|  fa_download  | Download       |  Downloads a file                               | Files only                          |
|  fa_hash      | File Hasher    |  Get the hash of a file                         | Files only                          |
|  fa_hexdump   | Hex View       |  Hexdump of a file                              | Files only (Slow if over 100 MB)    |
|  fa_office    | Adv. Preview   |  Previews an office file                        | Office or rich text files only      |
|  fa_overview  | Overview       |  Gets an overview of the file (Does not cache)  | None                                |
|  fa_pdfinfo   | PDF Info       |  Prints the metadata of a PDF file              | PDFs only                           |
|  fa_pefile    | PE File        |  Displays PE info                               | PE files only (.exe .dll etc.)      |
|  fa_preview   | Preview        |  Previews a file                                | Browser supported files (ie pdf jpg)|
|  fa_pstview   | PST Viewer     |  Lazy loading PST (Email) viewer                | Personal Folder files (ie PST, OST) |
|  fa_regview   | Reg View       |  Lazy loading registry viewer                   | Registry files (ie NTUSER.dat SAM)  |
|  fa_sqlite    | SQLite Viewer  |  Lazying loading SQLite viewer                  | SQLite files (.sqlite)              |
|  fa_strings   | Strings        |  Lists strings in a file                        | Files only                          |
|  fa_thumbnail | Thumbnail      |  Returns a thumbnail or icon of the file        | Image files only                    |
|  fa_timeline  | Log2timeline   |  Gets all Log2Timeline entries                  | None                                |

RegView requires the library https://github.com/williballenthin/python-registry

#Plugin Wish List

Below is a list of all the created and wanted plugins for Efetch. (OLD NEEDS UPDATED)

| Plugin        | Linux       | Windows      | Pure Python|
| ------------- |:-----------:|:------------:|:----------:|
| Preview       | Done        | Done         | Done       |
| Download      | Done        | Done         | Done       |
| Strings       | Beta        | Beta         | Beta       |
| Hex Dump      | Beta        | Beta         | Beta       |
| Office        | Beta        |              |            |
| PDF Meta      | Beta        |              |            |
| EXE Meta      | Beta        | Beta         | Beta       |
| IMAGE Meta    |             |              |            |
| Regestry      | Beta        |              |            |
| EVT/EVTX      |             |              |            |
| Clamav        |             |              |            |
| Cuckoo        |             |              |            |
| PST           | Beta        |              |            |
| ZIP           |             |              |            |
| TAR           |             |              |            |
| GZ            |             |              |            |
| Video Files   | Beta        |              |            |
| Audio Files   |             |              |            |
| Database      |             |              |            |
| VMDK          |             |              |            |
| VDI           |             |              |            |
| Plaso (logs)  | Beta        | Beta         | Beta       |
| Prefetch      |             |              |            |
| Web Files     |             |              |            |