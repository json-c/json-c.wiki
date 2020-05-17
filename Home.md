# JSON-C - A JSON implementation in C

## Overview

JSON-C implements a reference counting object model that allows you to easily 
construct JSON objects in C, output them as JSON formatted strings and parse 
JSON formatted strings back into the C representation of JSON objects.
It aims to conform to <a href="https://tools.ietf.org/html/rfc7159">RFC 7159</a>.

Fetch release tarballs from <a href="https://s3.amazonaws.com/json-c_releases/releases/index.html">the downloads page (Amazon S3)</a>.

### SHA-256 checksums:
These can be verified by running "openssl sha -sha256 json-c-0.14.tar.gz"
* SHA256(json-c-0.14-nodoc.tar.gz)= 99914e644a25201d82ccefa20430f7515c110923360f9ef46755527c02412afa
* SHA256(json-c-0.14.tar.gz)= b377de08c9b23ca3b37d9a9828107dff1de5ce208ff4ebb35005a794f30c6870

### MD5 checksums:
These can be verified by running "openssl md5 json-c-0.14.tar.gz"
* MD5(json-c-0.14-nodoc.tar.gz)= 4c1073eaf4b5acaee302933b78cf41b2
* MD5(json-c-0.14.tar.gz)= 72cbb065b43376d825cd521d115ae1f6

## Building
See [README.md](https://github.com/json-c/json-c/blob/master/README.md) for full details.
To setup JSON-C to build on your system please run:

    tar xzf json-c-0.14.tar.gz
    mkdir build
    cd build
    cmake -DCMAKE_INSTALL_PREFIX=/some/install/path ../json-c-0.14
    make all test install

If you are on Win32, from a Visual Studio "x64 Native Tools Command Prompt" or similar:

    mkdir build
    cd build
    cmake ../json-c-0.14
    msbuild "json-c.vcxproj" /m /verbosity:normal /p:OutDir=lib\

## Documentation
For detailed information on using json-c, refer to the 
<a href="http://json-c.github.com/json-c/">Doxygen generated API docs</a>.

## <a href="https://github.com/json-c/json-c">GIT Repository</a>

`git clone https://github.com/json-c/json-c.git`

## <a href="http://groups.google.com/group/json-c">Mailing List</a>

Send email to **json-c _at_ googlegroups _dot_ com**

You'll need to join the group first, see: https://groups.google.com/forum/?nomobile=true#!forum/json-c

## License
This program is free software; you can redistribute it and/or modify 
it under the terms of the MIT License.


## Checksums for older releases

See https://github.com/json-c/json-c/wiki/Old-Releases
