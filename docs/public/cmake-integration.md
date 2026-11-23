# CMake integration

## Add logger as a subdirectory

Add the logger source directory to an application and link the exported alias:

```cmake
add_subdirectory(logger)
target_link_libraries(my_application PRIVATE logger::logger)
```

The alias carries the public include directory for both build-tree and
installed consumers.

The library target is named `logger`, and CMake builds it with C90 settings:

```cmake
target_link_libraries(my_application PRIVATE logger::logger)
```

Disable tests while integrating logger into a parent build if needed:

```sh
cmake -S . -B build -DBUILD_TESTING=OFF
```

## Install and configure

```sh
cmake -S . -B build
cmake --build build
cmake --install build --prefix <install-directory>
```

The installation provides `include/logger.h`, the library archive or shared
binary, the `logger` executable, and `logger_targets.cmake` under
`lib/cmake/logger` (or the platform equivalent defined by
`CMAKE_INSTALL_LIBDIR`).

Set the install prefix during configuration:

```sh
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=<install-directory>
cmake --build build
cmake --install build
```
