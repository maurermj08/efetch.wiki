#Plugins

The majority of Efetch's functionality comes from plugins. There are three primary types of plugins. Hidden plugins that do a lot of work behind the scenes. Parent plugins that generally allow for displaying, filtering, searching, and browsing evidence. Finally, child plugins focus on displaying or analyzing an individual evidence item (i.e. a file, link, or folder). 

Plugins are strung together in the URL directory allowing for easy modification of the user interface. Generally helpful parent plugins like filter, search, case tree, and menu are first. Then they are followed by one or more browsing parent plugins like a tree, browser, list, or timeline. The last plugin is then normally the child plugin 'fa_analyze' for it shows all compatible child plugins.

#Plugin List (0.2.0 Alpha)

##Parent Plugins

A parent plugin accepts one or more child plugins. I.E. In the case of '/fa_tree/fa_filebrowser/fa_analyze/' fa_tree and fa_filebrowser would be considered parent plugins. Some plugins such as browser and timeline can be both a child and parent plugin.

| Plugin             | Name           | Description                            | Split           | Notes              |
| ------------------ |:--------------:|:--------------------------------------:|:---------------:|:------------------:|
|  fa_casetree       | Evidence       |  Displays all evidence in a case       | Vertical        | Requires ?case=    |
|  fa_menu           | Menu Bar       |  Simple menu bar                       | Horizontal      | Requires ?case=    |
|  fa_tree           | Tree           |  Lazy loading browser tree             | Vertical        | Ignores dir filters|
|  fa_dirtree        | Dir. Tree      |  Lazy loading directory only tree      | Vertical        | Ignores filter     |
|  fa_filetree       | File Tree      |  Lazy loading file browser tree        | Vertical        | Really just a list |
|  fa_browser        | Browser        |  Simple File Browser                   | Horizontal      | No child required  |
|  fa_dirbrowser     | Dir. Browser   |  Simple Directory Browser              | Horizontal      | No child required  |
|  fa_filebrowser    | File Browser   |  Simple File Browser                   | Horizontal      | No child required  |
|  fa_list           | List           |  Displays files & folders in a list    | Horizontal      | No child required  |
|  fa_dirlist        | Dir. List      |  Displays folders using a list view    | Horizontal      | No child required  | 
|  fa_filelist       | File List      |  Displays files using a list view      | Horizontal      | No child required  |
|  fa_entirelist     | Entire List    |  Displays files & folders from all dirs| Horizontal      | No child required  |
|  fa_timelinelist   | Timeline & List|  Displays files folders & timeline     | Horizontal      | No child required  | 
|  fa_timeline       | Log2timeline   |  Gets all Log2Timeline entries         | Horizontal      | No child required  |
|  fa_filter         | Filter Bar     |  Adds a filter bar                     | Horizontal      |                    |
|  fa_regsearch      | Reg. Search Bar|  Adds a regex search bar               | Horizontal      |                    |
|  fa_search         | Search Bar     |  Adds a wildcard bar                   | Horizontal      |                    |
|  fa_listener       | Listener       |  Allows the use of plugins across tabs | None            |                    |   
|  fa_header         | Header         |  Displays Efetch header                | Horizontal      |                    |          
|  fa_loader         | Loader         |  Shows a loading gif while child loads | None            |                    |
|  fa_blank          | Blank          |  Blank iframe (use if issue loading)   | None            |                    |

##Child Plugins

Child plugins are plugins that do not or cannot have a child associated with them.  I.E. In the case of '/fa_tree/fa_filebrowser/fa_analyze/' fa_analyze would be the child plugin.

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
| PST           |             |              |            |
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