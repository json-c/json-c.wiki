WIP notes about a new v0.14 release.
See also [#487](https://github.com/json-c/json-c/issues/487)

# Prerequisites/tasks:
* Before creating this, we should close out [#334](https://github.com/json-c/json-c/issues/334), fully implementing cmake for builds and eliminating the autoconf machinery.
    * autoconf machinery is gone now, I believe two things remain to be sorted out:
    * WON'T DO: #570- Figure out what needs to be done with Android.configure.mk
    * #569 - Handling of -Bsymbolic-function in CMakeLists.txt is deficient
* DONE: Analyze 0.13 branch to see if anything was missed.
* Analyze APIs to produce list of changes (added/removed/updated funcs, etc...), and detect backwards compat issues
* Create tentative release notes
    * DONE: collect first draft of commits worth mentioning (range: d582d3ae5..31f1ab2be)
    * erh: Revise first draft of commits into polished list
    * Assemble a list of issues & PRs closed
    * Assemble list of contributors
    * Exclude mentioning anything already included (merged or cherry-picked) in the 0.13.1-20180305 release.

* … what else?

# List of things that are included in this release as compared to [v0.13](https://github.com/json-c/json-c/tree/json-c-0.13):

* ...write me...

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
