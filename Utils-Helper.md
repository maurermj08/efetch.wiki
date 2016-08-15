# Utils Helper

The helper object is very important to anyone creating an Efetch python plugin. The helper has many functions that can aid the creation of a plugin.

get_request_value(self, request, variable_name, default=None)
        Gets the value of a variable in either a GET or POST request

get_query_string(self, request, default_query='')
        Returns the query string of the given request

get_query(self, request)
        Gets the Kibana Query from the request

get_theme(self, request)
        Gets the Kibana Theme from the request

get_filters(self, request, must=[], must_not=[])
        Gets the Kibana Filter from the request

get_mimetype(self, encoded_pathspec, file_path, repeat=2)
        Returns the mimetype for the given file

get_inode(self, encoded_pathspec)
        return self._decode_pathspec(encoded_pathspec).inode

get_file_path(self, encoded_pathspec)
        Returns the full path of the given path spec

get_file_name(self, encoded_pathspec)
        Returns the file name with extension of the given path spec

get_file_directory(self, encoded_pathspec)
        Returns the full path of the parent directory of the given path spec

get_file_extension(self, encoded_pathspec)
        Returns the file extension of the given path spec

guess_file_mimetype(self, encoded_pathspec, ignore_cache=False)
        Returns a mimetype based on the files extension

get_cache_directory(self, encoded_pathspec, parent_directory='files')
        Returns the full path of the directory that should contain the cached evidence file

get_cache_path(self, encoded_pathspec, parent_directory='files')
        Returns the full path to the cached evidence file

is_file_cached(self, encoded_pathspec, parent_directory='files')
        Returns True if the evidence file is cached and false if it is not cached

get_file_information(self, encoded_pathspec, pathspec)
        Returns a dictionary of key information within a File Entry

get_efetch_dictionary(self, encoded_pathspec, index='*', cache=False, fast=False)
        Creates and returns an Efetch object from an encoded path spec

cache_file(self, efetch_dictionary, file_entry=False)
        Caches the provided file and returns the files cached directory

guess_mimetype(self, extension)
        Returns the assumed mimetype based on the extension