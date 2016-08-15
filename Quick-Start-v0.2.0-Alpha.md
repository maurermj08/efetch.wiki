# Install

Please follow the install guide **[Install Guide](https://github.com/maurermj08/efetch/wiki/Install-Guide)**.


# Running Efetch

The easiest way to run Efetch is to use the default settings.

```bash
sudo python efetch.py
```

The default settings bind Efetch to **localhost** and port **8080**. If you navitage to http://localhost:8080 you should see the case management page. Before you can start using Efetch you must add a case and then add evidence.

![case_management](https://cloud.githubusercontent.com/assets/13810976/13866678/68be9cd4-ec8e-11e5-91a3-dfa7338ba97b.PNG)


# Adding Evidence

Here is a link to a dog themed test image [here](https://drive.google.com/file/d/0B9Zsu2NCSzb8V2hfLWdYTTZiYjA/view?usp=sharing) that can be used with Efetch.

##Plaso/Log2timeline

Create a plaso file using Log2timeline:

```bash
log2timeline.py test.plaso EfetchTestCase.E01
```

Add evidence using Plaso/Log2timeline:

```bash
psort.py -o efetch test.plaso
```

You will be prompted for an image name.

Please note that you must create a new .plaso file after installing Efetch, for Efetch requires a change to the file_stat plugin to work! This will be fixed in the next release of Plaso! 

##Alternative Method

Efetch has an **add_evidence.py** script that can be used to quickly add evidence for testing. 

```bash
python add_evidence.py -i ~/EfetchTestCase.E01 -n TestEvidence
```


# Analyze

After adding the evidence you need complete the following steps be begin analysis.

1. Next, navigate to the following URL to begin a basic analysis:
`http://localhost:8080`
2. Create a case
3. Open the case
4. Press the **add evidence** button (All evidence added using psort.py should appear here!)


# Customizing

Once you have started Efetch, one of the most useful features is the ease of customizing the interface. Below are some example URLs. Please checkout the **[Plugins](https://github.com/maurermj08/efetch/wiki/Available-Plugins)** page for all the different options (Please change "test" to your current case).

###Classic (Default): 

http://localhost:8080/plugins/fa_header/fa_menu/fa_casetree/fa_dirtree/fa_filebrowser/fa_analyze/?case=test
![classic](https://cloud.githubusercontent.com/assets/13810976/13866681/68c3a4cc-ec8e-11e5-9ef6-a7778c7240c7.PNG)

###Filtered Timeline: 

http://localhost:8080/plugins/fa_header/fa_casetree/fa_filter/fa_tree/fa_timeline/fa_analyze/?case=test
![filtered_timeline](https://cloud.githubusercontent.com/assets/13810976/13866712/aa8d9f7a-ec8e-11e5-88df-296d6bdcc579.PNG)

###Modern Search: 

http://localhost:8080/plugins/fa_header/fa_casetree/fa_search/fa_dirbrowser/fa_filetree/fa_analyze/?case=test
![modernsearch](https://cloud.githubusercontent.com/assets/13810976/13866711/a8783308-ec8e-11e5-9349-2be913ac66f0.PNG)

###Dual Monitor:

http://localhost:8080/plugins/fa_header/fa_casetree/fa_tree/fa_listener/fa_analyze/?case=test 
http://localhost:8080/plugins/fa_casetree/fa_listener/fa_timeline/?case=test

![dual_monitor](https://cloud.githubusercontent.com/assets/13810976/13866679/68c19420-ec8e-11e5-9986-007576270f49.PNG)

