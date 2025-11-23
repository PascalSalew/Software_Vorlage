# Dateipfade in Python
Der „korrekte“ Python-Weg hängt ein bisschen davon ab, **was genau du tun willst**: Pfade bauen/prüfen, Verzeichnisse anlegen, oder *systemkonforme* Config-Ordner finden. Hier ist der heutige Best-Practice-Stack.

---

## 1) Pfade sauber handhaben: **`pathlib`**

`pathlib.Path` ist der moderne Standard (lesbarer als `os.path`):

```python
from pathlib import Path

cfg_dir = Path.home() / ".config" / "mein_tool"
cfg_file = cfg_dir / "config.toml"

cfg_dir.mkdir(parents=True, exist_ok=True)

print(cfg_file.exists())
print(cfg_file.read_text(encoding="utf-8"))
```

Vorteile:

* funktioniert plattformübergreifend (Windows/macOS/Linux)
* Operator `/` zum Pfad-Joinen
* viele nützliche Methoden (`exists`, `mkdir`, `glob`, …)

---

## 2) System-Config-Verzeichnisse korrekt finden: **`platformdirs`**

Wenn du Configs **an den üblichen OS-Orten** ablegen willst (statt „irgendwo im Projekt“), nutze `platformdirs`:

```bash
pip install platformdirs
```

```python
from platformdirs import user_config_dir, site_config_dir
from pathlib import Path

APP_NAME = "mein_tool"
APP_AUTHOR = "meine_firma"  # optional, v.a. für Windows

# pro User (empfohlen für normale Apps/CLI-Tools)
user_cfg = Path(user_config_dir(APP_NAME, APP_AUTHOR))
user_cfg.mkdir(parents=True, exist_ok=True)

# systemweit (z.B. /etc/… oder ProgramData)
system_cfg = Path(site_config_dir(APP_NAME, APP_AUTHOR))
system_cfg.mkdir(parents=True, exist_ok=True)

print("User config:", user_cfg)
print("System config:", system_cfg)
```

**Was das typischerweise ergibt:**

* **Linux:**

  * user: `~/.config/mein_tool/` (oder `$XDG_CONFIG_HOME/...`)
  * system: `/etc/xdg/mein_tool/` oder `/etc/...`
* **macOS:**

  * user: `~/Library/Application Support/mein_tool/`
  * system: `/Library/Application Support/mein_tool/`
* **Windows:**

  * user: `C:\Users\<you>\AppData\Roaming\mein_tool\`
  * system: `C:\ProgramData\mein_tool\`

Damit bist du automatisch „richtlinienkonform“ pro OS.

---

## 3) Typisches Muster: Config laden mit Fallbacks

Oft willst du mehrere Orte abklappern:

```python
from platformdirs import user_config_dir, site_config_dir
from pathlib import Path

APP = "mein_tool"

candidates = [
    Path(user_config_dir(APP)),
    Path(site_config_dir(APP)),
    Path("/etc/mein_tool"),           # optional extra
]

def find_config(filename="config.toml"):
    for d in candidates:
        p = d / filename
        if p.is_file():
            return p
    return None

cfg = find_config()
if cfg:
    print("Nutze config:", cfg)
else:
    print("Keine config gefunden, nutze Defaults.")
```

---

## 4) Wenn du „Projekt-lokale“ Configs willst

Z.B. für ein Repo-Tool: config im Projekt suchen.

```python
from pathlib import Path

def find_project_root(start=Path.cwd()):
    for p in [start, *start.parents]:
        if (p / ".git").exists() or (p / "pyproject.toml").exists():
            return p
    return start

root = find_project_root()
cfg = root / "config.toml"
```

---

## 5) Rechte & Sicherheit (kurz, aber wichtig)

* **User-Config** ist fast immer besser als systemweit.
  System-Config braucht Admin-Rechte und kann in Container/CI nerven.
* Nie blind in systemweite Ordner schreiben – zuerst prüfen/try-except.
* Für Secrets eher **Keyring/Secret Store** statt Klartext-Datei.

---

### Mini-Empfehlung

* **Pfad-Handling:** immer `pathlib`
* **OS-korrekte Config-Orte:** `platformdirs.user_config_dir()`
* **Systemweit nur wenn nötig:** `site_config_dir()`
