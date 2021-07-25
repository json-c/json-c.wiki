There are a variety of things that might be nice to change but that would be terribly backwards incompatible.  To do these, a new major version of json-c would be needed, so it makes sense to try to get them all in at the same time.  The following is a WIP list of what might be included in a json-c v1.0.

* Rename published APIs to be json-c specific, and eliminate conflicts with other libraries
    * Provide a libjson that includes ABI compatibility with old function names, but allow library users to link only against the newer core names.
* Rename published headers to avoid named that might be like to conflict.  Mentioned in [#585](https://github.com/json-c/json-c/pull/585). e.g.:
    * arraylist.h
    * debug.h (just drop this entirely)
    * linkhash.h
    * printbuf.h
    * Think about renaming internal-only headers too, to avoid conflicts when building json-c.
* Make json_type_null objects actual objects instead of NULL values.  (See https://github.com/json-c/json-c/issues/226)
* Change json_object_get_string() to skip the call to json_object_to_json_string() and simply return NULL for types object than json_object_string (See https://github.com/json-c/json-c/issues/478)
* Fail in json_tokener_parser() when not all input is used.
* Make all (most?) of linkhash.h private
    * Remove json_object_get_object()
    * Eliminate theoretically "invalid pointer comparisons" due to LH_EMPTY & LH_FREED (see Issue #641)
* Cause json_object_get_boolean() to return consistent values, probably by having json_type_object and json_type_array return 1.
    * Alternately, consider always returning 0 for anything other than json_type_boolean
    * Alternately, consider returning 1 only if the json_type_object or json_type_array are non-empty
* Adjust json_object_get_string_len() and other length APIs to use size_t or ssize_t, rather than int.  See one workaround in pr #664, which can then be removed.
* ...add more here...

# Use sized buffers instead of asciiz strings
e.g. https://github.com/json-c/json-c/pull/715, to support data with embedded nul bytes.

Should use some kind of buffer API, preferably not json-c specific, possible options: 
* https://github.com/nil0x42/dynbuf
    * Looks small and simple
    * No static allocator
    * MIT license
* https://github.com/jacob-navia/ccl
    * Has great docs
    * Includes lots of other features that we wouldn't ened
    * No static allocator
* http://www.wangafu.net/~nickm/libevent-2.1/doxygen/html/buffer_8h.html
    * Seems to be widely used
    * No static allocator
    * Specific to network communication?
* https://github.com/clibs/buffer
    * Looks small and simple
    * No static allocator
    * Accessing buffer contents requires function calls
    * MIT license

"Static allocator" means something like:

```
   const char *s = "...";
   buffer_t *buf = buffer_static_from_str(s, NULL);  // uses internal static buffer_t, valid until next call

   buffer_t b;
   buffer_static_from_str(s, &b);
```

For convenient ways to call e.g.:

```
    some_func_that_takes_buffer(buffer_static_from_str(s, NULL))
```