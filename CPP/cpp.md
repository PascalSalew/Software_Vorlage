# C++
C++ (oft im Deutschen als „CPP“ abgekürzt, weil die Dateiendung vieler Quelltexte `.cpp` ist) ist eine **kompilierte, statisch typisierte, Mehrparadigmen-Programmiersprache**. Sie wurde ab 1979 von Bjarne Stroustrup als Erweiterung von C entwickelt und ist heute ein ISO-Standard (C++98, 11, 14, 17, 20, 23 …).

### Was C++ ist (Kurzdefinition)

* **Kompiliert:** Code wird vor dem Ausführen in Maschinencode übersetzt → sehr schnell, aber Build-Schritt nötig.
* **Statisch typisiert:** Typen werden zur Compile-Zeit geprüft → mehr Sicherheit/Performance, aber mehr Typ-/Template-Komplexität.
* **Mehrparadigmen:** Unterstützt

  * prozedural (wie C),
  * objektorientiert (Klassen, Vererbung),
  * generisch (Templates),
  * funktional (Lambdas, immutables Patterns),
  * metaprogrammierend (Compile-Time-Berechnungen).
* **„Zero-Overhead“-Philosophie:** Abstraktionen sollen *nichts kosten*, wenn du sie nicht nutzt. Wenn du sie nutzt, sollen sie so effizient sein wie handgeschriebener Low-Level-Code.

---

## Was C++ von anderen Sprachen unterscheidet

### 1) **Sehr viel Kontrolle über Hardware & Speicher**

* Du kannst Speicher **manuell** verwalten (`new/delete`, Pointer), *oder* modern über RAII/Smart Pointers.
* Direkter Zugriff auf Bytes, Speicherlayouts, CPU-nahes Verhalten.
* Das ist einzigartig im Vergleich zu z.B. Python/Java/JavaScript, wo ein Garbage Collector oder Runtime vieles abstrahiert.

**Konsequenz:**
Maximale Performance & Steuerung – aber auch mehr Verantwortung (Leaks, UAF, UB).

---

### 2) **Performance-Fokus + deterministisches Verhalten**

* Kein verpflichtender Garbage Collector → keine unvorhersehbaren Stop-the-World-Pausen.
* Ideal für Echtzeit/Low-Latency: Games, Engines, Trading, Embedded, Robotics.

Andere Sprachen:

* Java/C#: oft sehr schnell, aber GC-Pausen möglich.
* Python/JS/Ruby: komfortabel, aber i.d.R. deutlich langsamer.

---

### 3) **Compile-Time-Metaprogrammierung**

* C++ kann *zur Compile-Zeit rechnen* und Code generieren (Templates, `constexpr`, Concepts).
* Dadurch entstehen extrem effiziente Libraries (z.B. Eigen, fmt, ranges).

Andere Sprachen:

* Haben auch Generics/Metaprogramming, aber selten so tief in der Compile-Time integriert.

---

### 4) **Abwärtskompatibilität und „historische Schichten“**

* C++ trägt viel Legacy mit sich:

  * C-Kompatibilität
  * alte Idiome + moderne Idiome koexistieren
* Ergebnis: Sprache ist mächtig, aber groß und manchmal „spiky“.

Viele neuere Sprachen (Rust, Go, Swift):

* Starten cleaner, weniger Altlasten, dafür weniger rückwärtskompatibel.

---

### 5) **Tooling/Ökosystem ist „näher an der Maschine“**

* Du baust oft mit CMake/Meson/Bazel, Linkern, Compilern, ABI-Fragen, Plattform-Details.
* Libraries sind häufig **Header+Binary** mit Compiler-Version-Kompatibilität.

Im Gegensatz zu z.B. Python oder Node:

* `pip install` / `npm install` und los geht’s, kaum ABI-Themen.

---

### 6) **Sprachdesign: „Du zahlst nur, was du nutzt“**

* Features sind optional:

  * Kein OOP-Zwang
  * Kein GC-Zwang
  * Keine Runtime-Zwangsschicht
* Du kannst ultra-low-level *oder* high-level schreiben – oft im selben Projekt.

In vielen Sprachen ist der Stil stärker vorgegeben (z.B. „alles ist Objekt“ in Java).


## Mini-Zusammenfassung

C++ ist **die Sprache, wenn du maximale Performance und Kontrolle brauchst**, und bereit bist, dafür mehr Komplexität zu akzeptieren.
Es unterscheidet sich vor allem durch **Hardwarenähe, Speicher-Kontrolle, deterministische Performance und extrem starke Compile-Time-Features** von „höheren“ Sprachen wie Python/Java/JS.



## Projekt management
Projekte werden mit CMake gemanaget. Es gibt verschiedene Build Systeme wie make oder ninja.

Änderungen werden mit git getracked.

Wie externe Pakete gehandelt werden hängt immer vom jeweiligen Paket ab. Eine entscheidungshilfe wird im folgenden gelistet.

## Externe Pakete

Es gibt keine ultimative richtige Antwort wie externe Pakete installiert werden soll. Wichtig ist nur, dass sie beim linken und compilen vorhanden sind. Dabei kann externe Software global auf einem System installiert werden oder für jedes Projekt inkludiert werden. Dem User ist dabei überlassen was am meosten Sinn ergibt.


Klar – hier ist ein kompaktes CheatSheet mit **wann was**, **welche Befehle** und **was genau passiert**.

---

## Entscheidungs-CheatSheet (Wann nehme ich was?)

### A) `find_package` + Paketmanager/Installationen

**Nimm das, wenn …**

* Lib groß/etabliert ist (Qt, OpenCascade, Boost, OpenSSL, Vulkan, …)
* du schnelle Builds willst
* Dependencies **nicht** in deinem Repo liegen sollen
* du über vcpkg/Conan/Systempakete installierst

**Pro**

* schnell & sauber
* keine Downloads im CMake
* gut für CI/Release

**Contra**

* Maschine/CI muss vorher paketiert/installed sein
* Versions-/Optionsdrift möglich, wenn nicht gepinnt

---

### B) Git Submodule/Subtree + `add_subdirectory`

**Nimm das, wenn …**

* du **genau diesen Commit/Fork** brauchst
* Offline-Build/Reproduzierbarkeit wichtig ist
* du die Lib patchen oder mitentwickeln willst
* Lib CMake-fähig ist

**Pro**

* Dependency ist im Source-Tree → reproduzierbar
* kein Netz beim Configure nötig
* volle Kontrolle

**Contra**

* Repo wird größer (Subtree) oder Submodule-Workflow nötig
* Updates musst du aktiv pflegen

---

### C) `FetchContent`

**Nimm das, wenn …**

* du “clone → cmake → build” ohne Extra-Git-Steps willst
* Lib klein/mittel oder header-only ist
* CI alles automatisch ziehen soll

**Pro**

* maximal bequem für Nutzer/CI
* Versionspinning über Tag/Commit direkt in CMake
* keine Git-Submodule-Hürde

**Contra**

* Netz beim CMake-Configure nötig (außer Cache)
* Dependency wird in deinem Build mitgebaut

---

### D) `ExternalProject_Add`

**Nimm das, wenn …**

* Dependency riesig/kompliziert ist
* du sie **separat** bauen/installieren willst
* sie kein gutes CMake-Target-Interface bietet
* du Fremd-Buildsysteme (Autotools/Make) kapseln willst

**Pro**

* starke Trennung/Control
* gut für “schwierige” Third-Party-Builds

**Contra**

* mehr Boilerplate
* Targets musst du oft selbst “importieren”

---

## Befehle-CheatSheet (CMake)

### Targets & Linken (Basis)

* `add_executable(app src/main.cpp)`
  Erstellt ein Build-Target (Exe).

* `add_library(lib …)`
  Erstellt ein Library-Target.

* `target_link_libraries(app PRIVATE lib::target)`
  Linkt `app` gegen `lib::target`.

  * `PRIVATE`: nur app nutzt es
  * `PUBLIC`: app nutzt es **und** vererbt Includes/Defines weiter
  * `INTERFACE`: nur Vererbung, nichts wird gebaut

* `add_subdirectory(path)`
  Fügt ein Unterprojekt (mit eigenem CMakeLists) hinzu → dessen Targets werden verfügbar.

---

## Befehle-CheatSheet (Strategien)

### A) `find_package`

```cmake
find_package(OpenSSL REQUIRED)
target_link_libraries(app PRIVATE OpenSSL::SSL OpenSSL::Crypto)
```

**Was passiert**

* Sucht `OpenSSLConfig.cmake` (oder `FindOpenSSL.cmake`)
* Wenn gefunden: stellt importierte Targets bereit (`OpenSSL::SSL`)
* `REQUIRED` → Abbruch wenn nicht gefunden

---

### B1) Git Submodule (Git-Seite)

```bash
git submodule add https://github.com/fmtlib/fmt.git external/fmt
git commit -m "add fmt submodule"
```

Clone inkl. Submodules:

```bash
git clone --recurse-submodules <repo>
# oder später:
git submodule update --init --recursive
```

**CMake-Seite**

```cmake
add_subdirectory(external/fmt)
target_link_libraries(app PRIVATE fmt::fmt)
```

**Was passiert**

* Git speichert nur URL + Commit-Pointer im Hauptrepo
* Beim Clone muss Submodule gefetched werden
* CMake baut die Lib als Unterprojekt und du linkst sie

---

### B2) Git Subtree (Git-Seite)

```bash
git subtree add --prefix external/fmt https://github.com/fmtlib/fmt.git 10.2.1 --squash
```

Update:

```bash
git subtree pull --prefix external/fmt https://github.com/fmtlib/fmt.git 10.2.1 --squash
```

**CMake identisch**

```cmake
add_subdirectory(external/fmt)
target_link_libraries(app PRIVATE fmt::fmt)
```

**Was passiert**

* Code liegt vollständig im Repo
* Kein Submodule-Workflow nötig
* CMake behandelt es wie normales Unterprojekt

---

### C) FetchContent

```cmake
include(FetchContent)

FetchContent_Declare(fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt.git
  GIT_TAG 10.2.1
)

FetchContent_MakeAvailable(fmt)

target_link_libraries(app PRIVATE fmt::fmt)
```

**Was passiert**

* `Declare`: Quelle/Version registrieren
* `MakeAvailable`: Download in Build-Tree (`_deps/...`), CMake der Lib ausführen,
  Targets bereitstellen
* Danach wie normale Targets linkbar

---

### D) ExternalProject_Add

```cmake
include(ExternalProject)

ExternalProject_Add(zlib_ext
  GIT_REPOSITORY https://github.com/madler/zlib.git
  GIT_TAG v1.3.1
  CMAKE_ARGS -DCMAKE_INSTALL_PREFIX=<INSTALL_DIR>
)

ExternalProject_Get_Property(zlib_ext install_dir)

add_library(zlib STATIC IMPORTED)
set_target_properties(zlib PROPERTIES
  IMPORTED_LOCATION "${install_dir}/lib/libz.a"
  INTERFACE_INCLUDE_DIRECTORIES "${install_dir}/include"
)

target_link_libraries(app PRIVATE zlib)
```

**Was passiert**

* CMake erzeugt Meta-Target mit Steps: download → configure → build → install
* Du definierst danach eine `IMPORTED`-Lib, die auf das Install-Ergebnis zeigt
* Linken wie gewohnt

---

## Mini-Faustregel (1 Zeile)

**Erst `find_package`, sonst `FetchContent`; nur wenn Kontrolle/Offline nötig → Git-vendor; nur bei Spezialfällen → ExternalProject.**

Wenn du willst, kann ich dir daraus direkt ein Template-Repo bauen (CMakeLists + Optionen + Beispiel mit vcpkg/Conan-Fallback).
