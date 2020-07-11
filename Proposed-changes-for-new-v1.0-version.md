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
* ...add more here...