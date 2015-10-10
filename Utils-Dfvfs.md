This utility provides an easy to use interface into Digital Forensics Virtual File System (dfvfs). There is a significant learning curve required to use the current version of dfvfs. Therefore, this tool was created to provide an easy way to access the most commonly used features of dfvfs.

![](http://cdn.meme.am/instances2/400x/1428522.jpg)

### Constructor

**DfvfsUtil(source)**
* Source: Full path to the image/folder to open with dfvfs

`dfvfs_util = DfvfsUtil("/mnt/ewf_mount1/ewf1")`

### Methods

**Icat(full_path, output_path, ignore_case=False)**
* Full Path: Full path to the evidence file to write to disk
* Output Path: The path where it will write to file
* Ignore Case: If true the full path to the evidence is not case sensitive

**GetFile(full_path, ignore_case=False)**
* Full Path: Full path to the file to get
* Ignore Case: If true the search is not case sensitive
* Returns: a file-like object (instance of file_io.FileIO) or None if not found

`hosts_file = dfvfs_util.GetFile("/WINDOWS/system32/drivers/etc/hosts")`

`hosts_file = dfvfs_util.GetFile("/windows/SYSTEM32/dRiVeRs/eTc/HOSTs", True)`

**ListDir(dir_path, recursive=False)**
* Directory Path: The path to the directory to list
* Recursive: Lists the provided directory and all sub directories
* Returns: a list of all the file full paths and directory paths in the provided directory

`system32_file_list = dfvfs_util.ListDir("/Windows/System32/")`

`list_everything = dfvfs_util.ListDir("/", True)`

**FileExists(full_path)**
* Full Path: Full path to the file to check
* Returns: True if found False if not found 

**DirExists(dir_path)**
* Directory Path: The path to the directory to check
* Returns: True if found False if not found

**SearchForFiles(file_name, dir_path='/', recursive=True)**
* File Name: Name of the file to search for
* Directory Path: Directory to search
* Recursive: If true, searches Directory Path and all sub directories
* Returns: List of full path's to matching files or None for no matches

**SearchForDirs(dir_name, path='/', recursive=True)**
* Directory Name: Name of the directory to search for
* Directory Path: Directory to search
* Recursive: If true, searches Directory Path and all sub directories
* Returns: List of path's to matching directories or None for no matches

![](http://cdn.meme.am/instances2/500x/1428561.jpg)