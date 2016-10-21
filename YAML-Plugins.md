# YAML Plugins

YAML plugins make it easy to rapidly deploy new plugins. YAML plugins can be found in the _/etc/efetch_plugins.yml_ file. **Efetch** automatically detects any changes the plugin file. Note, these plugins require caching the file.

# Quick Example

## Running Command on File
The only required fields for a plugin are the **name** and **command**. Below is a basic example:

```
clamscan:
  name: Clam Scan
  command: "clamscan '{{ file_cache_path }}'"
```

Adding this to the plugins file will add a new **CLAM SCAN** option to the **analyze** view of all files.

## Limiting File Types
There are two ways to limit the file types by **mimetypes** or by **extensions**. Below is an example of a **PDFTOTEXT** plugin that will only be visible in the **analyze** view to files with a **.pdf** extension:

```
pdftotext:
  name: pdftotext
  extensions: [ 'pdf' ]
  command: "pdftotext '{{ file_cache_path }}' -"
```

However, a better option would be to limit it by **mimetypes** encase a file has a different extension:. 

```
pdftotext:
  name: pdftotext
  mimetypes: [ 'application/pdf' ]
  command: "pdftotext '{{ file_cache_path }}' -"
```
## Display Files
The **file** option allows returning a file instead of the results of the command. Below is an example of a PDF OCR plugin that returns a new PDF where the text can be searched. 

```
pdfocr:
  name: PDF OCR
  mimetypes: [ 'application/pdf' ]
  command: "pypdfocr '{{ file_cache_path }}'"
  file: "{{ file_cache_dir }}*_ocr.pdf"
```

## Icon
The **icon** option sets the icon displayed in the **analyze**. The icons come from [Font Awesome](http://fontawesome.io/icons/). Below is an example of the **CLAM SCAN** plugin with a bug icon.

```
clamscan:
  name: Clam Scan
  icon: fa-bug
  command: "clamscan '{{ file_cache_path }}'"
```

## Popularity
The **popularity** option sets the ordering of the plugins. The popularity should be a number 1-10, with the default value of 5. The default value should generally be used, but if you want to move the plugin up and down in the list, simply increase or decrease the value.  
