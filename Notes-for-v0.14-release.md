WIP notes about a new v0.14 release.
See also [#487](https://github.com/json-c/json-c/issues/487)

# Prerequisites/tasks:
* DONE: Before creating this, we should close out [#334](https://github.com/json-c/json-c/issues/334), fully implementing cmake for builds and eliminating the autoconf machinery.
    * autoconf machinery is gone now
    * WON'T DO: #570- Figure out what needs to be done with Android.configure.mk
    * DONE: #569 - Handling of -Bsymbolic-function in CMakeLists.txt is deficient
* DONE: Analyze 0.13 branch to see if anything was missed.
* DONE (thanks @besser82!) Analyze APIs to produce list of changes (added/removed/updated funcs, etc...), and detect backwards compat issues
    * Results: removed lh_abort(), lh_table_lookup(), json_tokener_error_size changed from 14 to 15 due to a new value in the enum.
    * Other "high severity" results are internal to json_object_private.h, and thus not of concern
    * 9 new functions added:
        * json_object_get_uint64 ( struct json_object const* jso )
        * json_object_new_null ( )
        * json_object_new_uint64 ( uint64_t i )
        * json_object_set_uint64 ( struct json_object* jso, uint64_t new_value )
        * json_tokener_get_parse_end ( struct json_tokener* tok )
        * json_tokener_validate_utf8 ( char const c, unsigned int* nBytes )
        * json_abort ( char const* message )
        * json_object_from_fd_ex ( int fd, int in_depth )
        * json_parse_uint64 ( char const* buf, uint64_t* retval )
* Create tentative release notes
    * DONE: collect first draft of commits worth mentioning (range: d582d3ae5..31f1ab2be)
    * erh: Revise first draft of commits into polished list
    * Assemble a list of issues & PRs closed
    * DONE: Assemble list of contributors, included in ChangeLog
        `git log -r d582d3ae..0a070ef3 | grep Author | sort -u`

    * Exclude mentioning anything already included (merged or cherry-picked) in the 0.13.1-20180305 release.

* … what else?

# List of things that are included in this release as compared to [v0.13](https://github.com/json-c/json-c/tree/json-c-0.13):

This is meant to go in ChangeLog.
DRAFT DRAFT DRAFT - needs polishing, and check whether any other issues/PRs are worth including here.

## Removals/deprecations
* f83cf24 -  Remove the previously deprecated bits.h and the lh_abort() function.
* a190314  -     Remove the previously deprecated lh_table_lookup() function, in favor of lh_table_lookup_ex().
* 0992aac - Remove the TRUE and FALSE defines.
Above are already in ChangeLog

* 95737df9 - Remove autoconf machinery, we're using cmake now.
* With the addition of json_tokener_get_parse_end(), access to internal fields of json_tokener is considered deprecated now.

## Bug fixes
* PR#389 - 5ea6a0 - Add an assert to explicitly crash when _ref_count is corrupted, instead of a later "double free" error.
* f8c632f5 - Issue #407: fix incorrect casts in calls to ctype functions (isdigit and isspace) so we don't crash when asserts are enabled on certain platforms and characters > 128 are parsed.
* e3752b5 - Issue #418: Fix docs for json_util_from_fd and json_util_from_file to say that they return NULL on failures.
* e8cec5c9,7a9075c16 - Fixed misalignment in JSON serialization when JSON_C_TO_STRING_SPACED and JSON_C_TO_STRING_PRETTY are used together.

* 506a32d4 - issue #422 -     json_object.c:set errno in json_object_get_double() when called on a json_type_string object with bad content.
* 485f2a0 -     Issue #486: append a missing ".0" to negative double values to ensure they are serialized as floating point numbers.
* 374ffe8 - Issue #463: fix newlocale() call to use LC_NUMERIC_MASK instead of LC_NUMERIC, and remove incorrect comment.
eae040a8 - Issue #488: use JSON_EXPORT on functions so they are properly exported on Windows.
* 518f337c - Issue #539: use an internal-only serializer function in json_object_new_double_s() to avoid potential conflicts with user code that uses the json_object_userdata_to_json_string serializer.


## Improvements and new features
* f2e991a3, etc.... - The realm CMake support
    * 581b94b3 - Add a shim script to ease shift from autoconf to cmake.
    * XXX this needs more explanation, incl -DDISABLE_WERROR=ON, etc...

* df7833e,8b162c4,31f1ab2 - Format json-c with clang-format tool and update the style guide (STYLE.txt) to explain that all files should be run through clang-format before being committed.
    * Since many lines of code have trivial changes now, when using git blame, be sure to specify -w

* 05b41b15 - Add a json_tokener_get_parse_end() function to replace direct access of tok->char_offset.
    * The char_offset field, and the rest of the json_tokener structure remain exposed for now, but expect a future release to hide it like is done with json_object_private.h

* Various improvements to the build on Windows systems, including properly exporting all public functions.  Only partial support for <VS2013
* Improvements to documentation including function effects on refcounts, when passing a NULL is safe, a numerous other changes.

* baed9983 - Add a json_object_from_fd_ex() function, to allow the max nesting depth to be specified.
Many updates were made to test cases, increasing code covered.  3d3b0149 - There is now a quick way (JSONC_TEST_TRACE=1) to turn on shell tracing in tests.
* 010f33d4 - Add a json_object_new_null() function which simply returns NULL.  Its use is not recommended.

* 0ffdbb2 - Add a JSON_TOKENER_VALIDATE_UTF8 option to json_tokener that will reject a JSON message with the new value json_tokener_error_parse_utf8_string (see enum json_tokener_error) if it is not valid UTF8.

* 3c3b5920,etc... - Add support for one extra bit of magnitude in positive integers, up to uint64_t.
    * New methods:
        * json_object_new_uint64(uint64_t)
        * uint64_t json_object_get_uint64(json_object)
        * json_object_set_uint64(json_object, uint64_t)
    * json_tokener will parse values up to UINT64_MAX (18446744073709551615)
    * Existing methods returning int32_t or int64_t will cap out-of-range values at INT32_MAX or INT64_MAX.
    * The implementation includes the possibility of easily extending this to larger sizes in the future.

* The size of struct json_object has decreased from 96 bytes to 88 bytes.

# Task details
## Previous release analysis:
* Most recent commit not on the json-c-0.13 branch: `d582d3ae5afdc5d42a972cdf4fee6b731f6fe539`
* First commit on the json-c-0.13 branch: `1f3bc5f20cab88ac3b46a66b28b1fb51d65bbda4`
* 62 commits in d582d3..json-c-013
    * 59k lines of changes, raw
    * 509 lines of changes w/o generated files.
    * After a review of diffs, I can confirm that all changes on the json-c-0.13 branch, other than those specific to that release, are present on the master branch as well.  i.e. we didn't forget to forward port anything.
## Next release commits:
* There are 205 commits between d582d3ae5..31f1ab2be  (master as of 2020-04-04)
    * 190 commits after excluding those that have been released in json-c-0.13.1-20180305 already.
    * ~50 changes worth mentioning
