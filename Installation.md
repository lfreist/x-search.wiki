This chapter will guide you through the installation for usage within another C++ (CMake) project and for developing x-search.

# Using x-search
## Include into C++ (CMake) Project using git modules
1. Clone the repository into your projects root directory
```bash
mkdir third_party
git submodule add https://github.com/lfreist/x-search third_party/
git submodule update --init --recursive
```
2. Add the following snippet to your `CMakeList.txt` file:
```cmake
add_subdirectory(third_party/x-search)
include_directories(third_party/x-search/include)
```
3. Include `x-search` components into your source files:
```c++
// example.cpp
#include <xsearch/xsearch.h>

// ...
```
4. Link the x-search library:
```cmake
add_executable(example example.cpp)
target_link_libraries(example PRIVATE xsearch)
```

# Developer Guide
1. Clone the repository:
```bash
git clone https://github.com/lfreist/x-search
```
2. Start programming
3. Check the style of the source files: `make check_style`
4. Run tests: `make test`