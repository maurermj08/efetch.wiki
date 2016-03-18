# Drivers

A driver is a special plugin that parses **partitionable evidence items** into one or more new **evidence items**. Drivers must be able to put all newly parsed evidence into the database in the appropriate format. In addition, they must have an icat(evidence, output_file) function for exporting evidence to disk.For example, a driver can get all partitions out of a raw image or gather information on all files within a zip file. 

For Efetch there are two primary drivers. These are the Sleuthkit driver (REMOVED IN 0.2.0-alpha) and the DfVFS driver (Only option in 0.2.0-alpha). Due to the goal of DfVFS "provide a generic interface for accessing file-system objects, for which it uses several back-ends that provide the actual implementation of the various storage media types, volume systems and file systems", it is likely that DfVFS will continue to be the most complete driver for Efetch. 

It is highly recommended that all developers focus on contributing to DfVFS rather than developing new drivers for Efetch.