The C++ library `x-search` provides different components for fast external string search.

It includes two different kinds of APIs: First, a simple yet powerful one-function API and second a more complex (but even more powerful) API that enables developers to adjust the search exactly to their needs.

Lets start by introducing x-search's simple API for building a basic grep-like search tool.

# Create a simple grep-like executable using x-search:
> This executable is very limited and only supports counting or printing matching lines.

1. Include `x-search` to your project as described [here](https://github.com/lfreist/x-search/wiki/Installation#include-into-c-cmake-project-using-git-modules).
2. add the following code:
```c++
// my_grep.cpp
#include <xsearch/xsearch.h>
#include <iostream>

int main(int argc, char** argv) {
  auto searcher = xs::extern_search<xs::lines>(argv[1], argv[2], false, 1);
  for (auto const& line : *searcher->getResult()) {
    std::cout << line << '\n'
  }
}
```
3. Build it and link against xsearch as described [here]([here](https://github.com/lfreist/x-search/wiki/Installation#include-into-c-cmake-project-using-git-modules))

Done! We have created a grep-like command line search tool. Lets check if it can be as fast as GNU grep...

```bash
# GNU grep:
$ time grep Sherlock opensubtitles.en.txt > /tmp/grep.result

real    0m3.379s
user    0m2.525s
sys     0m0.843s

# Our implementation using x-search
$ time my_grep Sherlock opensubtitles.en.txt > /tmp/my_grep.result

real    0m1.154s
user    0m0.716s
sys     0m0.469s
```

Oh okay, we are 3 times *faster* than the golden standard GNU grep... With effectively 3 lines of code in our main function.

Your turn to play around a little bit to stress test x-search! The sample data that were used can be downloaded [here](https://object.pouta.csc.fi/OPUS-OpenSubtitles/v2016/mono/en.txt.gz). Just decompress them and start searching!
