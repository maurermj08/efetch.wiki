# Database

Efetch uses [PyDbLite](http://pydblite.readthedocs.org/en/latest/) for its database. Due to the design of PyDbLite, Efetch contains a series of databases. These databases include one case database and one database per each piece of evidence.

## Cases

The cases database contains a list of cases. Each case has an unique name and a list of associated root evidence.

## Evidence 

Evidence is broken into three categories. 
* **Root evidence** is a piece of evidence that is not part of any other evidence. For instance, a raw image of a system.
* **Evidence item** is the name given to all evidence found within any other evidence. These items are generally in the form of files and folders. 
* **Sub evidence** is an **evidence item** that can contain other evidence. For example, a partition within an image file or the contents of a zip file in a partition.