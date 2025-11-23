# Python

Python ist eine höhere Programmiersprache, die 1991 von Guido van Rossum veröffentlicht wurde. Sie ist heute eine der beliebtesten Sprachen weltweit und wird in Bereichen wie Webentwicklung, Datenanalyse, KI/ML, Automatisierung, wissenschaftlichem Rechnen, Backend-Entwicklung und vielen weiteren eingesetzt.

🐍 Was ist Python?

Python ist …

Interpretierte Sprache
→ Der Code wird direkt von einem Interpreter ausgeführt, ohne dass er vorher kompiliert werden muss.

Dynamisch typisiert
→ Variablen brauchen keinen Datentyp beim Anlegen; der Typ wird zur Laufzeit bestimmt.

Multi-Paradigma-Sprache
→ Unterstützt sowohl objektorientierte, funktionale als auch prozedurale Programmierung.

Plattformunabhängig
→ Python läuft auf Windows, macOS, Linux und vielen anderen Systemen.

Mit umfangreichem Ökosystem
→ Riesige Standardbibliothek + Millionen externer Pakete (z. B. NumPy, Django, FastAPI, Pandas).

Für gute Lesbarkeit entworfen
→ Klare, einheitliche Syntax („There should be one— and preferably only one —obvious way to do it.“ – Zen of Python)
## 0) Grundprinzipien (Merke)

* **Nie** global ins System-Python installieren. Viele Distros blocken das inzwischen via PEP 668 („externally managed environment“). Lösung: **immer venv / tool-env nutzen**. ([TurnKey Linux][1])
* **Abhängigkeiten gehören in Projektdateien** (`requirements*.txt` oder `pyproject.toml`) + idealerweise ein **Lockfile** für Reproduzierbarkeit. ([PyDevTools][2])

---

## 1) Klassischer Standard-Workflow: `venv + pip + requirements.txt`

### Projekt anlegen

```bash
mkdir meinprojekt
cd meinprojekt
python -m venv .venv
```

### venv aktivieren

**Linux/macOS (bash/zsh):**

```bash
source .venv/bin/activate
```

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

### pip updaten

```bash
python -m pip install --upgrade pip
```

### Pakete installieren

```bash
pip install requests rich
```

### requirements.txt erzeugen (Snapshot)

```bash
pip freeze > requirements.txt
```

### Aus requirements.txt installieren

```bash
pip install -r requirements.txt
```

**Tipp:**

* Für *App/Lib-Entwicklung* lieber **Top-Level Dependencies** pflegen (siehe pip-tools unten), nicht nur blinde `freeze`-Snapshots.

---

## 2) Besser reproduzierbar: `pip-tools` (requirements.in → requirements.txt)

`pip-tools` trennt *was du willst* von *was wirklich installiert wird*.

### Installation

```bash
pip install pip-tools
```

### requirements.in (nur Top-Level)

`requirements.in`

```
requests
rich
```

### Lockfile bauen

```bash
pip-compile requirements.in   # erzeugt requirements.txt mit konkreten Versionen
```

### Sync/Install exakt nach Lock

```bash
pip-sync requirements.txt
# oder
pip install -r requirements.txt
```

---

## 3) Moderner Workflow (2025-State-of-the-art): `uv`

`uv` ist extrem schnell und kombiniert venv + pip-Ersatz + Lockfiles. ([docs.astral.sh][3])

### Neues Projekt

```bash
uv init meinprojekt
cd meinprojekt
```

Erzeugt u.a. `pyproject.toml`, `.venv`, `uv.lock`. ([docs.astral.sh][3])

### venv (falls du manuell startest)

```bash
uv venv
source .venv/bin/activate   # Win: .venv\Scripts\activate
```

### Abhängigkeiten hinzufügen

```bash
uv add requests rich
```

### Alles aus Lock installieren/synchronisieren

```bash
uv sync
# exakt wie gelockt:
uv sync --locked
```

### Run ohne Aktivierung

```bash
uv run python main.py
```

**Wann uv?**

* Wenn du schnelle Installs/Resolver willst, oder „ein Tool für alles“. ([DataCamp][4])

---

## 4) Poetry (All-in-one Packaging & Dependency Mgmt)

Poetry verwaltet venv, deps, build/publish. ([betterstack.com][5])

### Init

```bash
poetry new meinprojekt
cd meinprojekt
```

### Deps

```bash
poetry add requests rich
poetry add --group dev pytest ruff
```

### Install / Shell

```bash
poetry install
poetry shell
```

### Run

```bash
poetry run python main.py
```

**Wann Poetry?**

* Wenn du eine Library baust/publishen willst und ein striktes Packaging-Setup möchtest.

---

## 5) Empfohlene Projektstruktur

```
meinprojekt/
  pyproject.toml        # moderne deps/metadata (uv/poetry/pdm)
  uv.lock               # (falls uv) reproduzierbarer Lock
  requirements.in       # (falls pip-tools) Top-Level deps
  requirements.txt      # gelockte deps für Deploy
  .venv/                # lokale virtuelle Umgebung
  src/meinprojekt/      # Code
  tests/                # Tests
  README.md
  .gitignore
```

**.gitignore-Minimum**

```
.venv/
__pycache__/
*.pyc
.env
dist/
build/
*.egg-info/
```

---

## 6) Dev-Tools „Baseline“

In fast jedem Projekt sinnvoll:

```bash
# mit pip
pip install ruff black pytest mypy pre-commit

# mit uv
uv add --group dev ruff black pytest mypy pre-commit

# mit poetry
poetry add --group dev ruff black pytest mypy pre-commit
```

Kurzrollen:

* **ruff**: Linter + Formatter (sehr schnell)
* **black**: opinionated Formatter (wenn nicht ruff-format)
* **pytest**: Tests
* **mypy**: Typchecks
* **pre-commit**: Hooks vor Git-Commit

---

## 7) „Do & Don’t“ Schnellcheck

✅ **Do**

* pro Projekt **eigene venv**
* deps versionieren (`requirements.txt` oder `uv.lock/poetry.lock`)
* `pyproject.toml` nutzen, wenn du modern arbeiten willst ([PyDevTools][2])

🚫 **Don’t**

* `sudo pip install ...`
* System-Python „vermüllen“ → führt zu PEP 668-Fehlern/Chaos ([Stack Overflow][6])
* Lockfiles ignorieren, wenn Reproduzierbarkeit wichtig ist

---

## 8) Mini-Rezepte

### Neues kleines Script-Projekt (simpel)

```bash
python -m venv .venv
source .venv/bin/activate
pip install <deps>
pip freeze > requirements.txt
```

### Team-/Deploy-Projekt (reproduzierbar)

**Option A: uv**

```bash
uv init
uv add <deps>
uv sync --locked
```

**Option B: pip-tools**

```bash
python -m venv .venv
pip install pip-tools
# requirements.in pflegen
pip-compile
pip-sync
```

---

Wenn du willst, kann ich dir als nächstes ein Beispiel-Repo-Template (mit pyproject, ruff-Config, pre-commit, CI-Snippet) direkt fertig hinschreiben.

[1]: https://www.turnkeylinux.org/blog/python-externally-managed-environment?utm_source=chatgpt.com "Python PEP 668 - working with \"externally managed ..."
[2]: https://pydevtools.com/handbook/explanation/pyproject-vs-requirements/?utm_source=chatgpt.com "Why Should I Choose pyproject.toml over requirements.txt ..."
[3]: https://docs.astral.sh/uv/guides/projects/?utm_source=chatgpt.com "Working on projects | uv - Astral Docs"
[4]: https://www.datacamp.com/tutorial/python-uv?utm_source=chatgpt.com "The Ultimate Guide to the Fastest Python Package Manager"
[5]: https://betterstack.com/community/guides/scaling-python/poetry-vs-pip/?utm_source=chatgpt.com "Poetry vs Pip: Choosing the Right Python Package Manager"
[6]: https://stackoverflow.com/questions/75608323/how-do-i-solve-error-externally-managed-environment-every-time-i-use-pip-3?utm_source=chatgpt.com "externally-managed-environment\" every time I use pip 3?"
