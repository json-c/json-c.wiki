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