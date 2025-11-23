# Cmake

Grundlegende Verwendung von CMake(Target-basiert, ab CMake ~3.15+).
---

## 1) Mindestmaß: das kleinste sinnvolle CMake-Setup

**Projektstruktur**

```
myapp/
  CMakeLists.txt
  src/
    main.cpp
```

**CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.16)

project(MyApp
  VERSION 0.1.0
  LANGUAGES CXX
)

add_executable(myapp
  src/main.cpp
)

target_compile_features(myapp PRIVATE cxx_std_20)
```

**Das ist wirklich das Minimum**, damit:

* CMake weiß, was gebaut wird
* du einen Target hast
* du einen C++-Standard setzt, ohne globale Flags

---

## 2) Weitere wichtige Einstellungen (sollte man fast immer setzen)

### a) Compiler-Warnings sauber pro Target

```cmake
target_compile_options(myapp PRIVATE
  $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic>
  $<$<CXX_COMPILER_ID:MSVC>:/W4>
)
```

### b) Build-Typ & Standard-Outputs

```cmake
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "" FORCE)
endif()

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
```

### c) Optionen (Feature-Toggles)

```cmake
option(MYAPP_BUILD_TESTS "Build tests" ON)
option(MYAPP_ENABLE_SANITIZERS "Enable sanitizers" OFF)
```

### d) Sanitizer-Support (Debug)

```cmake
if(MYAPP_ENABLE_SANITIZERS)
  target_compile_options(myapp PRIVATE -fsanitize=address,undefined)
  target_link_options(myapp PRIVATE -fsanitize=address,undefined)
endif()
```

### e) Separate Targets für Libraries

```cmake
add_library(mycore
  src/foo.cpp
  src/foo.hpp
)

target_include_directories(mycore PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)
target_compile_features(mycore PUBLIC cxx_std_20)

target_link_libraries(myapp PRIVATE mycore)
```

---

## 3) Nice-to-have Einstellungen (Qualität / Komfort)

### a) unity builds / PCH

```cmake
set_target_properties(mycore PROPERTIES UNITY_BUILD ON)

target_precompile_headers(mycore PRIVATE
  <vector> <string> <memory>
)
```

### b) ccache (schnellere Builds)

```cmake
find_program(CCACHE_PROGRAM ccache)
if(CCACHE_PROGRAM)
  set(CMAKE_CXX_COMPILER_LAUNCHER ${CCACHE_PROGRAM})
endif()
```

### c) LTO / IPO (Release schneller)

```cmake
include(CheckIPOSupported)
check_ipo_supported(RESULT ipo_ok)
if(ipo_ok)
  set_property(TARGET myapp PROPERTY INTERPROCEDURAL_OPTIMIZATION TRUE)
endif()
```

### d) clang-tidy optional

```cmake
find_program(CLANG_TIDY clang-tidy)
if(CLANG_TIDY)
  set_target_properties(mycore PROPERTIES CXX_CLANG_TIDY ${CLANG_TIDY})
endif()
```

---

## 4) Externe Bibliotheken einbinden

Es gibt **3 Hauptwege**:

### Weg A: `find_package` (System / vcpkg / Conan)

```cmake
find_package(fmt CONFIG REQUIRED)

target_link_libraries(myapp PRIVATE fmt::fmt)
```

> Vorteile: sauber, schnell, Standardweg.

---

### Weg B: `FetchContent` (CMake lädt Repo selbst)

```cmake
include(FetchContent)

FetchContent_Declare(
  fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt.git
  GIT_TAG 10.2.1
)
FetchContent_MakeAvailable(fmt)

target_link_libraries(myapp PRIVATE fmt::fmt)
```

> Vorteile: kein externes Setup nötig, Versionspinning.

---

### Weg C: `add_subdirectory` (Vendor/ im Repo)

```
vendor/fmt/...
```

```cmake
add_subdirectory(vendor/fmt)
target_link_libraries(myapp PRIVATE fmt::fmt)
```

> Vorteil: offline / komplett vendored.

---

## 5) „Module“ mit CMake erstellen

Meist meint man damit **Bibliotheks-Module/Targets**.

### a) Normale Library (statisch / shared)

```cmake
add_library(mymodule STATIC
  src/mymodule.cpp
  include/mymodule/mymodule.hpp
)

target_include_directories(mymodule
  PUBLIC  ${CMAKE_CURRENT_SOURCE_DIR}/include
  PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src
)

target_compile_features(mymodule PUBLIC cxx_std_20)
```

### b) Header-only „Modul“

```cmake
add_library(myheaders INTERFACE)
target_include_directories(myheaders INTERFACE include)
target_compile_features(myheaders INTERFACE cxx_std_20)
```

### c) Beispiel-Projektlayout mit Subdirs

**Top-Level CMakeLists**

```cmake
add_subdirectory(core)
add_subdirectory(app)
```

**core/CMakeLists**

```cmake
add_library(core ...)
```

**app/CMakeLists**

```cmake
add_executable(app ...)
target_link_libraries(app PRIVATE core)
```

---

### (Optional) C++20-Modules Support (noch nicht überall stabil)

Falls du wirklich **C++20-Modules** meinst:
CMake unterstützt das inzwischen, aber Compiler-Support ist teils noch wackelig.

Basic-Beispiel (Clang/MSVC neu):

```cmake
target_sources(mycore
  PUBLIC
    FILE_SET cxx_modules TYPE CXX_MODULES FILES
      src/mycore.ixx
)
```

Nur nutzen, wenn Toolchain passt.

---

## 6) Externe Software kompilieren (z.B. Autotools/Make/Ninja)

Dafür ist **ExternalProject_Add** da:

```cmake
include(ExternalProject)

ExternalProject_Add(ext_zlib
  GIT_REPOSITORY  https://github.com/madler/zlib.git
  GIT_TAG         v1.3.1
  CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=${CMAKE_BINARY_DIR}/third_party
  BUILD_BYPRODUCTS
    ${CMAKE_BINARY_DIR}/third_party/lib/libz.a
)
```

Wenn du danach linkst:

```cmake
add_library(zlib STATIC IMPORTED)
set_target_properties(zlib PROPERTIES
  IMPORTED_LOCATION ${CMAKE_BINARY_DIR}/third_party/lib/libz.a
  INTERFACE_INCLUDE_DIRECTORIES ${CMAKE_BINARY_DIR}/third_party/include
)

add_dependencies(zlib ext_zlib)
target_link_libraries(myapp PRIVATE zlib)
```

---

## 7) „Module für weitere Projekte, aber nicht exposed“

Du willst also interne Targets, die:

* du innerhalb des Projekts nutzt
* **aber nicht** exportierst / installierst / öffentlich machst

### a) Einfach: normale Lib + nur PRIVATE linken

```cmake
add_library(internal_util ...)
target_link_libraries(mycore PRIVATE internal_util)
```

Solange du **keine PUBLIC/INTERFACE Abhängigkeit** machst, ist sie außen unsichtbar.

---

### b) `OBJECT` Library (nur intern, kein eigenes Artefakt)

```cmake
add_library(internal_obj OBJECT
  src/secret1.cpp
  src/secret2.cpp
)

target_sources(mycore PRIVATE $<TARGET_OBJECTS:internal_obj>)
```

> Super für Implementierungs-„Module“, die nirgendwo anders hin sollen.

---

### c) Nicht installieren / nicht exportieren

Falls du installierst/exports hast:

```cmake
# NICHT in install(TARGETS ...) aufnehmen
# NICHT in export(...) aufnehmen
```

Optional noch:

```cmake
set_target_properties(internal_util PROPERTIES EXCLUDE_FROM_ALL TRUE)
```

Dann wird sie nur gebaut, wenn irgendwer sie braucht.

---

## Mini-Best-Practices (Merksätze)

* **Nie globale Flags** (`CMAKE_CXX_FLAGS`) wenn’s geht → alles auf Targets.
* **Alles ist ein Target**: Exe, Lib, Header-only, externe Lib.
* **PUBLIC = API, PRIVATE = Implementation**.
* **target_compile_features statt -std=...**.
* **FetchContent** für reproduzierbare Dependencies.

---

Wenn du willst, kann ich dir auch ein kleines Template-Repo-Layout (App + Lib + Tests + FetchContent + Install/Export) als vollständiges Beispiel hinschreiben.

# DEBUG und RELEASE BUILD
A) Single-Config Generatoren (Linux/macOS, Ninja, Unix Makefiles)

Da gibt’s pro Build-Ordner genau einen Build-Typ.

Debug
```bash
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug
cmake --build build-debug
```
Release
```bash
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
```

RelWithDebInfo (Release-Optimierung + Debug-Symbole)
```bash
cmake -S . -B build-relwithdebinfo -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build-relwithdebinfo
```

Was passiert hier?

-S . = Source dir (Projektwurzel)

-B build-debug = Build dir (separater Ordner)

-DCMAKE_BUILD_TYPE=Debug = wählt Debug-Flags

cmake --build … = baut mit dem Generator (Make/Ninja)

B) Multi-Config Generatoren (Visual Studio, Xcode, Ninja Multi-Config)

Hier wird kein CMAKE_BUILD_TYPE gesetzt, sondern pro Build-Aufruf gewählt.
```
cmake -S . -B build
cmake --build build --config Debug
cmake --build build --config Release
```

Wichtig: --config funktioniert nur bei Multi-Config.
Bei Ninja/Make ignoriert er das.

C) CMake Presets (sehr empfehlenswert)

In CMakePresets.json:
```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "debug",
      "generator": "Ninja",
      "binaryDir": "build-debug",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug"
      }
    },
    {
      "name": "release",
      "generator": "Ninja",
      "binaryDir": "build-release",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release"
      }
    }
  ]
}
```

Dann baust du so:
```
cmake --preset debug
cmake --build --preset debug

cmake --preset release
cmake --build --preset release
```