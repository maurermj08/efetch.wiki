# Overview

Currently Efetch does not follow proper RESTful design. However, it will be compliant before it is moved from Alpha to Beta.

Below is a list of the current resources:
* `/plugins/` - Gets the results of running a plugin on a specific file or set of files (Supports GET only)
* `/resources/` - Gets a specific static resource (Supports GET only)

![](http://i.imgur.com/3POtveC.jpg)

Plugins uses the following variables:
* **image_id** = The unique name to give the image i.e. demo_drive or joes_laptop_drive
* **plugin_name** = The unique lowercase name of a plugin
* **offset** = The offset in Bytes to the beginning of a partition on the image
* **fullpath** = The full path to the file using forward slashes __/__, i.e. /Windows/System32/drivers/etc/hosts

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

## Plugins

Plugin gets the results of a plugin against a specific file, set of files, and/or a plugin. There is no guarantee that the plugin will work on the provided file(s).

`/plugins/<name>/`
`/plugins/<parent name>/<child plugin>/`
`/plugins/<name>/<image_id>/<offset>/<type[p or i]>/<fullpath or inode>`