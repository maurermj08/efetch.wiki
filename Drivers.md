# Drivers

Drivers are used get information on all **evidence items** within a **partitionable evidence item**. For example, a driver can get all partitions out of a raw image or gather information on all files within a zip file. 

For Efetch there are two primary drivers. These are the Sleuthkit driver and the DfVFS driver. Due to the goal of DfVFS "provide a generic interface for accessing file-system objects, for which it uses several back-ends that provide the actual implementation of the various storage media types, volume systems and file systems", it is likely that DfVFS will continue to be the most complete driver for Efetch. 

It is highly recommended that all developers focus on contributing to DfVFS rather than developing new drivers for Efetch.