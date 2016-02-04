# Project Goals
* Enjoy ourselves.  We're not getting paid to do this, so if it isn't fun then why bother?
* Learn a lot.
* Make something we (and hopefully others) would want to use.  It should be easy enough to use that someone who is not technically savvy would still enjoy using it.
* Write our own code - **not** what any boss or company dictates we write!
* Choose our own tools and technologies to leverage - **not** those approved by some company's legal team or monetization strategy!

# Code Style
I don't know if anyone has any particular preferences, but let's at least agree on consistency.  A bunch of mixed up styles is abhorrent to the eyes, as I've discovered from personal experience.

DMK: I'd propose a max line length of 120, and 4 space indentation. Complex (read: long) conditions should be manually broken into easier, multi-line blocks, or evaluated before the statement they'll be used in, or put into their own separate functions, if they're found to be used often. There are various [indent styles](https://en.wikipedia.org/wiki/Indent_style); I tend to use 1TBS, but I'm not married to it. I like constants to be all caps, classes to begin with a cap and be camel-case, methods+functions to start with lower-case but be camel, and variables to be all lower-case, with underscore as a separator for clarity where required. Classes should be in their own header and implementation files, 1 per file, named the same thing as the class, unless the class has a private nested class.

# License
I was thinking we'd go all GPLv3 unless someone has a good reason to do otherwise.

DMK: Are we going to have an iOS version of the client on the App Store? I think GPLv3 and the App Store impose conflicting terms.

# Tools
Here's a dump of stuff I think would be fun to use in the course of this project (should the need for any of these arise):
* C++14 for the server.  Would be good to get compilation with zero warnings.  Should probably compile with -Wall -Wextra and -Werror.  Also would be good to make sure the code compiles with both GCC and Clang, and probably Visual Studio (VS2015 Community Edition is free).
* [ZeroMQ](http://zeromq.org)
* [Ninja](https://ninja-build.org)
* [Boost](http://www.boost.org)
* [Intel TBB](https://www.threadingbuildingblocks.org)
* [Cap'n Proto](https://github.com/sandstorm-io/capnproto)
* [spdlog](https://github.com/gabime/spdlog) (there are many good choices for logging though)
* [json for modern c++](https://github.com/nlohmann/json)
* [cxx-prettyprint](https://github.com/louisdx/cxx-prettyprint)
* [Coverity Scan](http://www.coverity.com/products/coverity-scan) (free for open source)
* [Travis CI](https://travis-ci.org) (integrates nicely with Github)
* [Codecov](https://codecov.io) (free for open source)
* [coveralls.io](https://coveralls.io) (free for open source)
* [Read the Docs](https://readthedocs.org)

# Features
Let's make another page to plan features.  I think for v1.0 we should aim for something relatively easy to achieve.

# Implementation Details
Let's make another page for this too.  I think a RESTful interface to the server is a cool idea.  Probably one in which JSON is exchanged.  TBD.