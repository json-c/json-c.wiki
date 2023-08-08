WIP notes about a new v0.17 release.

# Prerequisites/tasks:
* DONE: Review existing issues & PRs
    * DONE: Close old, irrelevant or obsolete ones
    * DONE: Merge useful PRs
        * DONE: `json_patch_apply()` - https://github.com/json-c/json-c/pull/702
        * DONE: stdint types for old copilers - https://github.com/json-c/json-c/pull/679
    * DONE: Identify additional fixes/improvements that should be included before branching
* DONE: Ensure CI builds are working
* DONE: Collect list of commits (see below)
* Wait briefly to see if anyone find further issues (~3-4 days => 8/10)
* DONE: Cross-check commits vs. ChangeLog
* Run through steps in RELEASE_NOTES.txt

***

# Task details
## Previous release analysis:
* https://github.com/json-c/json-c/compare/master...json-c-0.16
* The json-c-0.16 branch has only 2 commits (update version, generate docs)
## Next release commits:
* There are 84 new commits as of 2023/08/08 - https://github.com/json-c/json-c/compare/json-c-0.16...master

## Raw commit log extract
Clean these up and drop in ChangeLog (if not already present)
* Stop linking a copy of _json_c_strerror() (strerror_override.c) into the tests. #812
* docs: update to Internet Standard reference
* Bump up the minimum cmake version to 3.9. #774
* Issue #570: note brief instructions for building on Android.
* Problem: cmake 3.25.1 warns about CMP0042 not being set;  Solution: set it explictly to OLD behavior
* Problem: confusing error message in snprintf_compat.h; Solution: fix it to reflect what's happening properly
* Problem: modern CMake warns about version 2.8; Solution: set it at 2.8.12
* Fixed `test_int_get` expected output
* Added basic tests for `json_object_get_int`, `json_object_get_int64`, `json_object_get_uint64`
* Update expected output for test_parse, missed in the previous commit.
* Explicitly check for integer overflow/underflow when parsing integers with JSON_TOKENER_STRICT.
* Apply same EINVAL handling to json_parse_uint64() as was done for json_parse_int64().  Document that overflow/underflow for these functions is not an error, but sets errno=ERANGE.
* Issue #792 - set errno=EINVAL if parsing the string in json_parse_int64 fails, to match the docs for json_object_get_int.
* Small update to README file it could be necessary to execute make install
* get_time_seed(): silence warning emitted by Coverity Scan static analyzer
* json_pointer.c: Move idx_val declaration to top of function
* json_inttypes.h: Define ssize_t on windows platforms
* Fix build with clang-15+
* Fix typos found by codespell
* Apply some of the fixes from PR #740, although by using size_t instead of castings.
* Issue #705: disable locale handling when building for a uClibc system because its duplocale() function (intentionally) crashes.
* When serializing with JSON_C_TO_STRING_PRETTY set, keep the opening and closing curly or square braces on same line for empty objects or arrays.  Issue #778.
* Update Travis links to point at travis-ci.com instead of travis-ci.org
* Entirely drop mode bits from open(O_RDONLY) to avoid warnings on certain platforms.  Fixes issue #779.
* Trim a few travis builds, update others to more recent toolchains.
* Fix the expected output for test_set_serializer.
* Add test to check for the memory leak mentioned in issue #781
* Fix memory leak with emtpy strings in json_object_set_string
* Fix issue #775 - use a loop instead of list(TRANSFORM ...) to support cmake < 3.12.
* Merge pull request #776 from stoeckmann/typo ; Fix typo
* Fix #771/#768 by marking usage() as "noreturn" instead of using "FALLTHRU" in the case statement where it'd called.
* Merge pull request #769 from An7ar35/issue-768; Issue #768
* missing 'FALLTHRU' added to sort out error messages when using "-Werror=implicit-fallthrough" flag
* Unset NDEBUG so assert() is enabled in all tests.  One more fix there when building with -DCMAKE_BUILD_TYPE=release.
* Specify dependent libraries, including -lbsd, in a more consistent way so linking against a static json-c works better.  Related issue #766
* Include the tests and apps directories at the _end_, since order in the cmake rules matters, and fix compile warnings now that we're building those sources with all the regular flags.
* Add --disable-static and --disable-dynamic options to the cmake-configure script.
* Note the DSIABLE_JSON_POINTER and DISABLE_EXTRA_LIBS build options on the README
* Add a "Getting Help" section to the README.
* Update the master branch to version 16.99
* Clarify how to set the uploaded release tarballs to be publically readable.
* json_object_from_fd_ex: fail if file is too large
* Create a json_pointer_private.h and move a few things there, fix test warnings, note array_list_insert_idx is private.* Add comments describing when the fields of the internal struct json_pointer_get_result are valid.
* Fix an uninitialized memory access in json_pointer.
* Adjust the behavior of the args passed to json_patch_apply to make it easier to do in place modifications, and add a struct json_patch_error to report more details on failures.
* Enable all disabled tests, add a few more including some with null documents.
* Fix json_patch_apply handling of removing the whole document (i.e. "path":"").
* Work around a somewhat misleading warning about "a function declaration without a prototype is deprecated in all versions of C" in test1.c
* Don't export json_pointer_get_internal, move json_object_array_insert_idx and json_patch_apply to the JSONC_0.17 section in json-c.sym
* json_patch: add first implementation only with patch application
* Added option to disable app build
* PR #679: add workaround for old compilers w/o stdint.h (i.e. VS2008 and earlier)
* Fix issue #823: add back json_number_chars, but only because it's part of the public API.
