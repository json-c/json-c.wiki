There are a variety of things that might be nice to change but that would be terribly backwards incompatible.  To do these, a new major version of json-c would be needed, so it makes sense to try to get them all in at the same time.  The following is a WIP list of what might be included in a json-c v1.0.

* Make json_type_null objects actual objects instead of NULL values.  (See https://github.com/json-c/json-c/issues/226)
* Change json_object_get_string() to skip the call to json_object_to_json_string() and simply return NULL for types object than json_object_string (See https://github.com/json-c/json-c/issues/478)
* ...add more here...