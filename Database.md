# Database

Efetch uses [PyDbLite](http://pydblite.readthedocs.org/en/latest/) for its database. Due to the design of PyDbLite, Efetch contains a series of databases. These databases include one case database and one database per each piece of evidence.

## Cases

The cases database contains a list of cases. Each case has an unique name and a list of associated root evidence.

## Evidence 

Evidence is broken into three categories. 
* **Evidence item** is the name given to all evidence. These items are generally in the form of files and folders.
* **Root evidence item** is an **evidence item** that is not part of any other evidence. For instance, a raw image of a system. 
* **Partitionable evidence item** is an **evidence item** that can contain other evidence. For example, a partition within an image file or a zip file.

## Evidence Item (curr_file)

**Evidence items** are stored in a database and based to plugins in the form of one or more dictionary objects. These objects contain the following keys:
* 	**id** The image id and offset of this evidence items parent evidence. Formatted as image_id + "/" + offset. This value is indexed.
* 	**pid** The id and full path of this evidence item. Formatted as id + "/" + full_path. This value is indexed.
* 	**iid** The id and inode or metadata address of this evidence item. Formatted as id + "/" + inode. This value is indexed.
* 	**image_id** The unique image id of this evidence items parent evidence. This value is indexed.
* 	**offset**  The offset of this evidence items parent evidence.
* 	**image_path** The full path to where this evidence is cached on disk. All evidence is cached before a plugin's get method is called. To open a file using a plugin in Python simply use open(curr_file['image_path']).
* 	**name** The file or directory name with extension.
* 	**path** The full path to the file or directory.
* 	**ext** The extension of a file. Blank if a directory.
* 	**dir** The parent directory of this file or directory. This value is indexed.
* 	**file_type** The file type of this evidence item, i.e. 'regular', 'directory', 'link'.
* 	**inode** The inode or metadata address for this evidence item.
* 	**mod** The last modified time for this evidence item.
* 	**acc** The last accessed time for this evidence item.
* 	**chg** The last changed time for this evidence item.
* 	**cre** The last created time for this evidence item.
* 	**size** The file size in bytes for this file as determined by the file system.
* 	**uid** The user id of this evidence item.
* 	**gid** The group id of this evidence item.
	


 