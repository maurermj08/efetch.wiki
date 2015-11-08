# Overview

Currently Efetch does not follow proper RESTful design. However, it will be compliant before it is moved from Alpha to Beta.

Below is a list of the current resources:
* `/image/` - Image is used to manage, needs updated for RESTful compliance (Needs to support GET, POST, and DELETE)
* `/plugin/` - Gets the results of running a plugin on a specific file or set of files (Supports GET only)
* `/analyze/` - Gets an interface to navigate files and view plugins of a specific image (Supports GET only)
* `/thumbnail/` - Gets the thumbnail of the specific file (Supports GET only)
* `/directory/` - Gets the directory view of a path or file's parent directory (Supports GET only)

![](http://i.imgur.com/3POtveC.jpg)

Each of these resources use the following variables:
* **image_id** = The unique name to give the image i.e. demo_drive or joes_laptop_drive
* **plugin_name** = The unique lowercase name of a plugin
* **offset** = The offset in Bytes to the beginning of a partition on the image
* **type** = The type of file reference, either a 'p' or 'i'. __P__ stands for path and __I__ stands for inode.
* **fullpath** = The full path to the file using forward slashes __/__, i.e. /Windows/System32/drivers/etc/hosts
* **inode** = The metadata-address of the file, either short or long format are accepted.

## Style

Efetch uses the Accept Header when determining the mimetype to return. Most plugins will ignore this value, because they only support one default mimetype. More advance plugins can use the accept metadata to choose different mimetypes to return.
```python 
# Define the route (URL) of my resource
@route('/book/:isbn')

def book_resource(isbn):
	book={'isbn':isbn}
	book.update(mydata[isbn])

	# get the Accept paramter from the HTTP Header
	accept=request.headers.get("Accept")

	# Choose the good representation according to the mimetype
	if MIME_HTML in accept:
		response.content_type=MIME_HTML
		return html_repr(book)
	elif MIME_JSON in accept:
		response.content_type=MIME_JSON
		return json_repr(book) 
	else:
		# default
		response.content_type=MIME_TEXT
		return txt_repr(book)
```
Reference: http://www.opikanoba.org/python/repr-bottle

## Image

Image needs quite a bit of work currently it supports the following format, but this will change.

`/image/add/<image_id>`

## Plugin

Plugin gets the results of a plugin against a specific file or set of files. There is no guarantee that the plugin will work on the provided file(s).

`/plugin/<name>/<image_id>/<offset>/<type[p or i]>/<fullpath or inode>`

## Analyze

Analyze is just a GUI for viewing and testing Efetch. Eventually this method will be either a separate tool or just a test file.

`/analyze/<image_id>/<offset>/<type[p or i]>/<fullpath or inode>`

## Directory

Directory is a special plugin that is built into Efetch core that allows for file navigation. This method will be eventually added as a plugin.

`/directory/<image_id>/<offset>/<type[p or i]>/<fullpath or inode>`

## Thumbnail

Thumbnail is a special plugin that is built into Efetch core that allows for the creation of thumbnail images of image files. This method maybe added as a plugin.

`/thumnail/<image_id>/<offset>/<type[p or i]>/<fullpath or inode>`
