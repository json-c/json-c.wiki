# JSON-C - A JSON implementation in C

(Note: this is the current site for json-c.  The content over at metaparadigm.com is obsolete.)

## Overview

JSON-C implements a reference counting object model that allows you to easily 
construct JSON objects in C, output them as JSON formatted strings and parse 
JSON formatted strings back into the C representation of JSON objects.

Fetch release tarballs from <a href="https://s3.amazonaws.com/json-c_releases/releases/index.html">the downloads page</a>.

Note: the <a href="/json-c/json-c/downloads">legacy github downloads page</a> is still available until they disable it, but any new releases will NOT be placed there.

## Building
To setup JSON-C to build on your system please run:

    ./configure --prefix=/some/install/path
    make
    make check
    make install


If you are on Win32 and are not using the VS project file, be sure 
to rename **config.h.win32** to **config.h** before building.

## Documentation
For detailed information on using json-c, refer to the 
<a href="http://json-c.github.com/json-c/">Doxygen generated API docs</a>.

There are also specific notes for <a href="http://json-c.github.com/json-c/json-c-0.10/README-WIN32.html">building on Win32</a>.

## <a href="https://github.com/json-c/json-c">GIT Reposository</a>

`git clone https://github.com/json-c/json-c.git`

## <a href="http://groups.google.com/group/json-c">Mailing List</a>

Send email to **json-c _at_ googlegroups _dot_ com**

## License
This program is free software; you can redistribute it and/or modify 
it under the terms of the MIT License.
