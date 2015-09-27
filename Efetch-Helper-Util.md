# Efetch Helper Util

## Methods
* `__init__(database)` - Initializes the Efetch Helper
* `get_mimetype(file_path)` - Gets the actual mimetype of a file using libmagic
* `guess_mimetype(extension)` - Returns the first mimetype for the provided extension
* `get_file(image_id, offset, input_type, path_or_inode, abort_on_error=True)` - Returns the file dictionary "object" that is used by Efetch and stored in the database
