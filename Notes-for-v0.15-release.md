WIP notes about a new v0.15 release.

# Prerequisites/tasks:
* DONE: https://github.com/json-c/json-c/issues/594 -  Some subsequent call of lh_get_hash not working 
* DONE: Review json-c-0.14 release branch
* DONE: Cross-check commits vs. ChangeLog  (see raw list of changes, below)
* Run through steps in RELEASE_NOTES.txt
    * DONE: Update AUTHORS
    * DONE: Create issues_closed_for_0.15.md file
    * DONE: Perform ABI check with https://github.com/lvc/abi-compliance-checker
        * Several theoretical issues are flagged in json_tokener.h due to changes in enum json_tokener_state and struct json_tokener.  However, those are documented as internal-use-only, so we're not considering this to be an ABI change.
        * 4 new symbols (functions) and 1 new constant are added.
    * Continue starting at the "Release creation" section.

# List of things that are included in this release as compared to [v0.14](https://github.com/json-c/json-c/tree/json-c-0.14):

See ChangeLog instead.

***

# Task details
## Previous release analysis:
* Most recent commit before the json-c-0.14 branch: `31ab57ca8ba4812dce46f96f9c3282dc5f4a4820` (master as of 2020-04-19T01:31:48Z)
    * `git merge-base master json-c-0.14`
* First commit on the json-c-0.14 branch: `4824a38318bebd24704057f190b7a2d196009920`
* 5 commits in 31ab57ca8ba4812dce46f96f9c3282dc5f4a4820..json-c-0.14
    * 16285 lines of changes, raw
    * 262 lines of changes w/o generated files.
    * Reviewed diffs, all necessary changes in 0.14 _are_ already in master.
## Next release commits:
* There are 109 commits between 31ab57ca8ba4812dce46f96f9c3282dc5f4a4820..78a0f2ea5da393ee19d4bc5a57679babf22b773f (master as of 2020-07-17)
    * ~30 changes worth mentioning


## Raw commit log extract
Clean these up and drop in ChangeLog (if not already present)
* Issue #471: always create directories with mode 0755, regardless of umask.
* Add a JSON_TOKENER_ALLOW_TRAILING_CHARS flag for json_tokener_set_flags() to
* allow multiple objects to be parsed from input even when JSON_TOKENER_STRICT is set.
* Add an apps directory, and a json_parse program to parse an input file and report on memory usage.  This is intended to provide a way, during development, to test out the memory and performance impacts of a change.
* Add an initial version of a benchmarking harness for json-c, to be able to more easily compare the performance of different library versions.
* Fix segmentation fault in CPUID check
* Issue #588/#589 - Detect broken RDRAND during initialization
* Fix integer overflows.
* Prevent division by zero in linkhash.
* support to build both static and shared libraries
* PR #592 -     Prevent out of boundary write on malicious input
* #601/#602 -     fix json_parse_uint64() usage of errno
* Issue #604: add check for __MINGW32__ in snprintf_compat.h
* #606  Improved support for IBM operating systems
* #614 - Prevent truncation on custom double formatters.
* #451/#617 -     CMake: Add an option to disable the use of thread-local storage.
* #535/#552 - split struct json_object
* Issue #626: Restore compatibility with cmake 2.8 by adjusting quoting and explicitly defining the PROJECT_VERSION* variables.
* #628 -     get_cryptgenrandom_seed: compat with old windows + fallback
* More fixes for old MSVC builds.
* fix issue 616: support the surrogate pair in split file.
* other incremental/partial parse fixes
* Issue #508/#634: `-fPIC` to link libjson-c.a with libs
* Add json_object_array_shrink() (and array_list_shrink()) and use it in json_
* tokener to minimize the amount of memory used.
* #639/#621 -     build: Add symbol versions to all exported symbols
*     Remove the obsolete config.h.win32
* #642 Fix a number of things with the generated docs, including translating triple-backtick code blocks into a form doxygen understands.
    *    Add some more detail about how to use json-c in README.md.
* Remove the THIS_FUNCTION_IS_DEPRECATED define, we stopped using it long ago.
* Issue #641: Add a cast to void * to address some theoretically undefined printf behavior.

