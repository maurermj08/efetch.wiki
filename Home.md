# Welcome to the Evidence Fetcher (Efetch) wiki! 
Evidence Fetcher (efetch) is a web-based file explorer, viewer, and analyzer. Efetch supports viewing hundreds of file types including office, registry, PST, image, and SQLite files. **Efetch** supports navigating RAW, E01, ZIP, GZ, TAR, VMDK, VHD, QCOW, and BZ2 files all thanks to [dfVFS](https://github.com/log2timeline/dfvfs/wiki). Additionally, it supports Apple Partition Map (APM), GPT, LVM, MBR, Volume Shadow Snapshots (VSS), ext2, ext3, ext4, FAT, HFS, HFS+, HFSX, NTFT, and UFS.

## Why should I use efetch?

**Efetch** is a great tool for performing quick triage on a wide range of evidence files. No need to Google how to mount a VMDK or VHD, simply navigate to the file and open it! Then from there navigate to any file you want to view inside that image! Have to run bash a command or a python script on a specific file in that evidence? Just add it to the YAML plugin file and refresh the pages!

# Beta 0.5.0 is coming soon!
This version includes an updated user interface, additional YAML plugin features, file upload support, and a powerful Ubuntu 16.04 docker image. Plugins are now categorized and searchable. 

# Beta 0.4.0 is here!
The newest version of **efetch** focuses on **ease of use** and **user experience**. The biggest difference is **efetch** can be used to navigate directly to an evidence file! No need to enter a **pathspec** manually. 

To get started please checkout the **[Install](https://github.com/maurermj08/efetch/wiki/Install-Guide)** and **[Quick Start](https://github.com/maurermj08/efetch/wiki/Quick-Start)** guides!

Navigating evidence with **efetch** is very simple:
![efetch_pathspec_viewer](https://cloud.githubusercontent.com/assets/13810976/19585127/e1bb1e08-9717-11e6-8fcf-069be4b4957c.gif)