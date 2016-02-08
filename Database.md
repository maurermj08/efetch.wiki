# Database

Efetch uses Elastic Search (currently version 2.0) for its database.

## Cases

The cases index contains a list of cases. Each case has an unique name and a list of associated root evidence.

* **name** Name of the case
* **description** Optional description of the case
* **evidence** A list of unique IDs of root evidence of a case

## Evidence 

Evidence is broken into three categories. 
* **Evidence item** is the name given to all evidence. These items are generally in the form of files and folders.
* **Partitionable evidence item** is an **evidence item** that can contain other evidence. For example, a partition within an image file or a zip file.
* **Root evidence item** is an **evidence item** that is not part of any other evidence. For instance, a raw image of a system. Root evidence maybe partitionable.

## Evidence

**Evidence items** are stored in at index elastic-evidence_[image_id]. These objects contain the following keys:
*       **_index** The index for this evidence item
*       **_id** The root and full path (same as PID) used for query evidence.
* 	**root** The image_id and dfVFS's root path, i.e. "xp/TSK", "linux/P2/TSK", "win7/P1/VSS2/TSK"  (None for subs of root)
* 	**pid** [Depreciated] The root and full path of this evidence item. Formatted as root + "/" + full_path (No trailing slash)
* 	**iid** The root and inode or metadata address of this evidence item. Formatted as id + "/" + inode (No trailing slash)
* 	**image_id** The unique image id of this evidence items parent evidence. This value is indexed.
* 	**image_path** The full path to where this evidence is cached on disk. All evidence is cached before a plugin's 
get method is called. To open a file using a plugin in Python simply use open(evidence['image_path']).
* 	**name** The file or directory name with extension. (No trailing slash)
* 	**path** The full path to the file or directory. (No trailing slash)
* 	**ext** The extension of a file. Blank if a directory.
* 	**dir** The parent directory's pid + '/'. (Trailing slash, root is just '/')
* 	**meta_type** The file type of this evidence item, i.e. 'File', 'Directory', 'Link'.
* 	**inode** The inode or metadata address for this evidence item.
* 	**mtime** The last modified time for this evidence item.
* 	**atime** The last accessed time for this evidence item.
* 	**ctime** The last changed time for this evidence item.
* 	**crtime** The last created time for this evidence item.
* 	**file_size** The file size in bytes for this file as determined by the file system. (Currently a list due to Log2Timeline fstat plugin)
* 	**uid** [Depreciated] The user id of this evidence item.
* 	**gid** [Depreciated] The group id of this evidence item.
*       **mimetype** The assumed or actual mimetype of the file. (Added post creation but will be there for all plugins)

**NOTE:** There can and will be other fields added, the listed are only the required fields
[Depreciated] = These fields will no longer be required and should not be referenced without a check

 