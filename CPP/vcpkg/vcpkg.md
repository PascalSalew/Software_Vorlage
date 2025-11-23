# VCPKG
**vcpkg** ist ein plattformübergreifender Paketmanager für C++-Bibliotheken.
Er erleichtert es, externe Libraries (z. B. Boost, fmt, SDL2, OpenCV, usw.) herunterzuladen, zu kompilieren und in dein Projekt einzubinden – unabhängig davon, ob du Visual Studio, CMake oder andere Build-Systeme nutzt.

### Kurz gesagt:

* **Installiert und verwaltet C/C++-Bibliotheken automatisch**
* **Funktioniert auf Windows, Linux und macOS**
* **Integriert sich sehr gut mit CMake** (`find_package()` funktioniert direkt)
* **Erspart manuelles Herunterladen, Kompilieren und Verwalten von Abhängigkeiten**
* **Unterstützt sowohl statische als auch dynamische Builds**

Damit ist vcpkg eine große Hilfe, um Projekte sauber und reproduzierbar aufzubauen, ohne Bibliotheken selbst kompilieren zu müssen.

## vcpkg installieren (Windows)

**Voraussetzungen**

* Git
* Visual Studio mit C++-Workload (MSVC)
* (optional) CMake, Ninja, PowerShell/Terminal
  Microsoft empfiehlt MSVC als Compiler unter Windows. ([Microsoft Learn][1])

**1) Repo klonen**

```powershell
cd C:\dev
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
```

Offizieller Weg: klonen + bootstrappen. ([GitHub][2])

**2) vcpkg bootstrappen**

```powershell
.\bootstrap-vcpkg.bat
```

Danach liegt `vcpkg.exe` im Ordner.

**3) (Optional, Classic-Mode) Integration in Visual Studio/MSBuild**

```powershell
.\vcpkg integrate install
```

Damit finden VS/MSBuild-Projekte installierte Libs automatisch. ([StudyPlan][3])

**4) (Empfohlen) Manifest-Mode pro Projekt nutzen**
Microsoft empfiehlt **Manifest-Mode** für neue Projekte. ([Microsoft Learn][4])
Du legst im Projekt-Root eine `vcpkg.json` an (neben `CMakeLists.txt` oder `.sln`). Dann verwaltet vcpkg Abhängigkeiten projektlokal in `vcpkg_installed/`. ([Microsoft Learn][5])

---

## Quick-Cheat-Sheet

### Grundbegriffe

* **Port** = Paketdefinition (z.B. `fmt`, `boost`).
* **Triplet** = Zielplattform/Build-Variante, z.B. `x64-windows`, `x64-windows-static`, `x64-linux`.
* **Classic-Mode**: globale Installation nach `<vcpkg-root>/installed`. ([Microsoft Learn][6])
* **Manifest-Mode**: projektlokal, Dependencies in `vcpkg.json`, auto-install. ([Microsoft Learn][4])

### Wichtige Commands

```powershell
# Hilfe / Version
vcpkg help
vcpkg version

# Ports suchen / Infos
vcpkg search fmt
vcpkg show fmt

# Installieren (Classic-Mode)
vcpkg install fmt
vcpkg install fmt:x64-windows
vcpkg install fmt --triplet x64-windows-static

# Entfernen / Liste
vcpkg remove fmt
vcpkg list

# Updates
git pull
vcpkg update
vcpkg upgrade --no-dry-run
```

### Manifest-Mode Workflows (empfohlen)

**1) Manifest anlegen**
`vcpkg.json`:

```json
{
  "name": "my-project",
  "version-string": "0.1.0",
  "dependencies": [
    "fmt",
    "nlohmann-json"
  ]
}
```

Manifest ist striktes JSON (keine `//`-Kommentare). ([Microsoft Learn][7])

**2) Port hinzufügen per CLI**

```powershell
vcpkg add port nlohmann-json
```

Das ergänzt `vcpkg.json`. ([vcpkg.io][8])

**3) Dependencies installieren**

```powershell
vcpkg install
```

Wenn `vcpkg.json` im Ordner liegt, schaltet vcpkg automatisch auf Manifest-Mode. ([Microsoft Learn][4])

### vcpkg in CMake benutzen

**Toolchain setzen** (einmal pro Configure):

```powershell
cmake -B build -S . ^
  -DCMAKE_TOOLCHAIN_FILE=C:/dev/vcpkg/scripts/buildsystems/vcpkg.cmake
```

Dann funktionieren `find_package(...)` etc. ([Microsoft Learn][9])

**Mit CMakePresets.json (nice-to-have)**

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "dev",
      "generator": "Ninja",
      "binaryDir": "build",
      "cacheVariables": {
        "CMAKE_TOOLCHAIN_FILE": "C:/dev/vcpkg/scripts/buildsystems/vcpkg.cmake"
      }
    }
  ]
}
```

### Triplets schnell merken

```powershell
vcpkg help triplet
vcpkg triplet list
```

* `x64-windows` = dynamisch (Standard)
* `x64-windows-static` = statisch linken
* `x86-windows` = 32-bit

### Features installieren

Manche Ports haben Features:

```powershell
vcpkg install sdl2[image,ttf]
```

### Export / Repro

```powershell
vcpkg export fmt --zip
```

(bei Manifest-Mode meist unnötig, da `vcpkg.json` reicht)

---

## Typische Setups

### A) Visual-Studio-Solution (Classic-Mode, schnell & global)

1. `vcpkg integrate install`
2. `vcpkg install <paket>:x64-windows`
3. In VS einfach `#include ...` und linken lassen.

### B) CMake-Projekt (Manifest-Mode, sauber & reproduzierbar)

1. `vcpkg.json` im Projekt
2. Toolchain via Preset / CMake-Argument
3. `cmake --preset dev` → vcpkg installiert automatisch. ([Microsoft Learn][9])

---

## Mini-Troubleshooting

* **Headers werden nicht gefunden**:
  Prüfe Triplet-Mismatch (`x64` vs `x86`) und ob Toolchain wirklich gesetzt ist. ([StudyPlan][3])
* **Manifest wird “nicht gefunden”**:
  Du bist evtl. im falschen Ordner oder hast noch Classic-Mode erwartet. vcpkg geht bei vorhandener `vcpkg.json` automatisch in Manifest-Mode. ([Microsoft Learn][4])
* **vcpkg auf neuestem Stand**:
  `git pull` im vcpkg-Ordner, dann ggf. `bootstrap-vcpkg.bat` nochmal.

---

Wenn du magst, kann ich dir als nächstes ein kleines Template-Repo-Layout mit `vcpkg.json`, `CMakePresets.json` und Beispiel-`CMakeLists.txt` zusammenstellen (für Windows/VS/Ninja).

[1]: https://learn.microsoft.com/en-us/vcpkg/get_started/get-started?utm_source=chatgpt.com "Tutorial: Install and use packages with CMake"
[2]: https://github.com/microsoft/vcpkg/discussions/23851?utm_source=chatgpt.com "vcpkg installation · microsoft vcpkg · Discussion #23851"
[3]: https://www.studyplan.dev/pro-cpp/vcpkg-windows?utm_source=chatgpt.com "Install vcpkg on Windows and Visual Studio"
[4]: https://learn.microsoft.com/en-us/vcpkg/concepts/manifest-mode?utm_source=chatgpt.com "Manifest mode"
[5]: https://learn.microsoft.com/en-us/vcpkg/consume/manifest-mode?utm_source=chatgpt.com "Tutorial: Install a dependency from a manifest file"
[6]: https://learn.microsoft.com/en-us/vcpkg/concepts/classic-mode?utm_source=chatgpt.com "Classic mode"
[7]: https://learn.microsoft.com/en-us/vcpkg/reference/vcpkg-json?utm_source=chatgpt.com "vcpkg.json Reference"
[8]: https://vcpkg.io/en/package/nlohmann-json.html?utm_source=chatgpt.com "nlohmann-json - vcpkg package"
[9]: https://learn.microsoft.com/en-us/vcpkg/users/buildsystems/cmake-integration?utm_source=chatgpt.com "vcpkg in CMake projects"
