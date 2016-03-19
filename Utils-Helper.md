#Efetch Helper

All plugins have access to the Efetch Helper. The Efetch Helper provides access to many common functions and to the database util.

### get_request_value(self, request, variable_name, default=None)
Gets the value of a variable in either a GET or POST request

### get_children(self, image_id, children, default_children = '')
Returns a forward slash delimited string of child plugins

### get_query_string(self, request, default_query='')
Returns the query string of the given request
example: '?case=test&variable=200'

### get_filter(self, request)
Returns the filter dictionary from a request

### get_mimetype(self, file_path, repeat=8)
Returns the mimetype for the given file

### cache_file(self, curr_file, create_thumbnail=True)
Caches the provided file and returns the files cached directory
If create_thumbnail is true then it will create a thumbnail for the file
