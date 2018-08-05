# Plugins

The majority of Efetch's functionality comes from plugins. Efetch has two types of plugins python plugins and YAML plugins. Python plugins are generally more complex plugins that may not require caching the file. Adding a new python plugin requires restarting Efetch. The YAML plugins can be created quickly by editing the Efetch plugin config file, /etc/efetch_plugins.yml. Efetch will automatically check for updates to this file.

## Python Plugin

### Python Core Plugins
These plugins are required for **efetch** to work properly and come with **efetch** by default.

| Plugin        | Name           | Description                                     | Requirements                        |
| ------------- |:--------------:|:-----------------------------------------------:|:-----------------------------------:|
|  analyze   | Analyze        |  Basic UI for browsing and analyzing files      | None                                |
|  download  | Download       |  Downloads a file                               | Files only                          |
|  overview  | Overview       |  Gets an overview of the file (Does not cache)  | None                                |
|  preview   | Preview        |  Previews a file                                | Browser supported files (ie pdf jpg)|
|  thumbnail | Thumbnail      |  Returns a thumbnail or icon of the file        | None                  |

### Python Plugins
These plugins are all the non-experimental plugins that come with **efetch** by default.

| Plugin        | Name           | Description                                     | Requirements                        |
| ------------- |:--------------:|:-----------------------------------------------:|:-----------------------------------:|
|  fa_hexdump   | Hex View       |  Hexdump of a file                              | Files only (Slow if over 100 MB)    |
|  fa_office    | Adv. Preview   |  Previews an office file                        | Office or rich text files only      |
|  fa_pdfinfo   | PDF Info       |  Prints the metadata of a PDF file              | PDFs only                           |
|  fa_pefile    | PE File        |  Displays PE info                               | PE files only (.exe .dll etc.)      |
|  fa_pstview   | PST Viewer     |  Lazy loading PST (Email) viewer                | Personal Folder files (ie PST, OST) |
|  fa_regview   | Reg View       |  Lazy loading registry viewer                   | Registry files (ie NTUSER.dat SAM)  |
|  fa_sqlite    | SQLite Viewer  |  Lazying loading SQLite viewer                  | SQLite files (.sqlite)              |
|  fa_strings   | Strings        |  Lists strings in a file                        | Files only                          |
|  fa_torrent   | Torrent        |  Displays torrent file meta data                | Bit-Torrent files                   |

## Elasticsearch Plugins
These plugins require Elasticsearch and come with **efetch** by default. However, these plugins may be hidden or disabled

| Plugin        | Name           | Description                                     | Requirements                        |
| ------------- |:--------------:|:-----------------------------------------------:|:-----------------------------------:|
|  fa_hash      | File Hasher    |  Get the hash of a file                         | Elasticsearch                      |
|  fa_star      | Toggle Bookmark|  Toggles the bookmark of a single pathspec      | Elasticsearch                   |
|  fa_timeline  | Log2timeline   |  Gets all Log2Timeline entries                  | Elasticsearch                   |

### Experimental Python Plugins
These plugins are all the experimental plugins that come with **efetch** by default. However, these plugins may be hidden or disabled. 

| Plugin        | Name           | Description                                     | Requirements                        |
| ------------- |:--------------:|:-----------------------------------------------:|:-----------------------------------:|
| fa_action | Action    |  Runs one plugin on multiple files (pathspecs)           | Elasticsearch                      |
| fa_attach | Index     |  Uses Apache Tika to index a file                        | Elasticsearch with mapping plugin  |
| fa_exifmap | Exif Map |  Shows GPS location of image on Google Maps              | Google Maps API Key (to embed)     |
| fa_image_ocr | Image OCR | Runs OCR on an image and displays the text      | tesseract-ocr (apt-get) pytesseract (pip)|

# YAML Plugins
YAML plugins can be found in the /etc/efetch_plugins.yml file. All these plugins require caching the file. For more information see the **[YAML Plugins Page](https://github.com/maurermj08/efetch/wiki/YAML-Plugins)**.

# Plugin Wish List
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
| IMAGE Meta    | Beta        |              |            |
| Regestry      | Beta        |              |            |
| EVT/EVTX      |             |              |            |
| Clamav        |             |              |            |
| Cuckoo        |             |              |            |
| PST           | Beta        |              | Beta       |
| Video Files   | Beta        |              |            |
| Audio Files   | Beta        |              | Beta       |
| Database      |             |              |            |
| Plaso (logs)  | Beta        | Beta         | Beta       |
| Prefetch      |             |              |            |
| Web Files     |             |              |            |