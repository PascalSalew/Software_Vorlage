# git


## Git Cheat Sheet (Alltags-Workflow)

### Setup & Basics

```bash
git init                     # neues Repo im Ordner
git clone <url>              # Repo klonen
git status                   # aktueller Zustand
git log --oneline --graph    # schöne Kurz-History
git config --global user.name "Name"
git config --global user.email "mail@x.de"
```

### Änderungen lokaler Dateien

```bash
git add <file>               # Datei zur Stage hinzufügen
git add .                    # alles stagen
git commit -m "msg"          # Commit erstellen
git commit --amend           # letzten Commit ergänzen/ändern
git restore <file>           # ungestagte Änderungen verwerfen (neu)
git checkout -- <file>       # alt, macht ähnliches
git diff                     # unstaged diff
git diff --staged            # staged diff
```

### Branching

```bash
git branch                   # Branches anzeigen
git branch <name>            # neuen Branch erstellen
git switch <name>            # Branch wechseln (neu)
git checkout <name>          # alt
git switch -c <name>         # neuer Branch + wechseln
git merge <branch>           # Branch in aktuellen mergen
git rebase <branch>          # aktuellen auf <branch> "umhängen"
git branch -d <name>         # Branch löschen (safe)
git branch -D <name>         # Branch löschen (force)
```

**Merge vs Rebase (Daumenregel):**

* **merge**: wenn History „ehrlich“ bleiben soll, Team-Standard, PR-Merge.
* **rebase**: wenn du deinen Feature-Branch sauber auf aktuelle main ziehen willst, **nur lokal** oder vor PR.

### Remote / Pull / Push

```bash
git remote -v                # remotes anzeigen
git fetch                    # remotes holen, nix mergen
git pull                     # fetch + merge (oder rebase)
git pull --rebase            # fetch + rebase
git push                     # aktuellen Branch pushen
git push -u origin <branch>  # upstream setzen
git push --force-with-lease  # "sicheres" Force-Push
```

### Stash (Zwischenparken)

```bash
git stash push -m "wip"      # Änderungen weglegen
git stash list               # Stash-Liste
git stash pop                # anwenden + entfernen
git stash apply <id>         # nur anwenden
```

### Tags / Releases

```bash
git tag                      # Tags anzeigen
git tag v1.2.3               # Lightweight tag
git tag -a v1.2.3 -m "rel"   # Annotated tag
git push origin v1.2.3       # Tag pushen
git push origin --tags       # alle Tags pushen
```

### Undo / Recovery

```bash
git reset --soft HEAD~1      # Commit zurück, Änderungen bleiben staged
git reset --mixed HEAD~1     # Commit zurück, Änderungen bleiben unstaged
git reset --hard HEAD~1      # Commit + Änderungen weg (danger)
git revert <hash>            # Commit "rückgängig-Commit" (safe für main)
git reflog                   # Rettungsanker: zeigt alte HEADs
```

### Nützliche Shortcuts (Aliase)

```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --decorate"
```

---

## Andere Repos sinnvoll einbinden

Es gibt mehrere Strategien. Welche „richtig“ ist, hängt davon ab, ob du:

* fremde Abhängigkeiten **nur konsumierst**
* Abhängigkeiten **mitentwickelst**
* **exakt reproduzierbare Builds** brauchst
* **Upstreams** regelmäßig ziehen willst

### 1) **Git Submodule** (Repo als „Pointer“ einbinden)

**Wann gut:**
Wenn du eine externe Lib exakt in einer Version fixieren willst und Updates bewusst ziehen möchtest. Besonders bei C++-libs üblich.

**Einbinden:**

```bash
git submodule add <url> external/<name>
git submodule update --init --recursive
```

**Klonen mit Submodules:**

```bash
git clone --recurse-submodules <url>
```

**Update auf neueste Upstream-Version:**

```bash
cd external/<name>
git fetch
git checkout <tag/branch/hash>
cd ../..
git add external/<name>
git commit -m "Update submodule <name>"
```

**Pros**

* klare Versionsfixierung (hash)
* dein Repo bleibt leicht
* Upstream sauber getrennt

**Cons**

* zusätzlicher Step beim Klonen
* „Submodule-UX“ ist etwas hakelig
* Branch-Workflows brauchen Disziplin

**Tipp:** Nutze Submodules für **Drittlibraries**, nicht für eng gekoppelte interne Komponenten.

---

### 2) **Git Subtree** (Repo wird „eingeklappt“)

Subtree kopiert die History/Files in dein Repo, bleibt aber update-fähig.

**Wann gut:**
Wenn du keine extra Submodule-Komplexität willst und trotzdem Upstream-Updates ziehen möchtest.

**Einbinden:**

```bash
git subtree add --prefix=external/<name> <url> <branch> --squash
```

**Upstream Updates ziehen:**

```bash
git subtree pull --prefix=external/<name> <url> <branch> --squash
```

**Pros**

* kein Spezial-Klon nötig
* Dateien sind „normal“ im Repo
* einfacher für CI/Users

**Cons**

* Repo wird größer
* Mergen/Updates manchmal konfliktlastig
* optionales `--squash` verliert Detail-History

---

### 3) **Vendor/Copy-Paste Snapshot** (als Code reinlegen)

**Wann gut:**
Wenn die Abhängigkeit klein/stabil ist oder du **voll offline/air-gapped** arbeiten musst.

**Pros**

* maximal simpel
* keine Git-Extras nötig
* 100% reproduzierbar

**Cons**

* du bist für Updates/Security selbst zuständig
* schwer nachzuvollziehen, woher Code kam

**Best practice:**
Lege eine `THIRD_PARTY.md` an, mit Quelle, Version, Lizenz und Datum.

---

### 4) **Abhängigkeit nur als Binary/Package**

In C++ meist via:

* **vcpkg**
* **Conan**
* System-Packages (apt, brew, pacman)

**Wann gut:**
Wenn du nicht in der Lib hackst, sondern sie nur benutzt; du willst saubere Build-Pipelines.

**Pros**

* kein Vendor-Code im Repo
* Updates/Versionierung über Paketmanager
* super für CI und Multi-Plattform

**Cons**

* du brauchst Paket-Infra
* manchmal schwer für „exotische“ libs

**Faustregel**

* **Apps/Produkte:** Paketmanager bevorzugen
* **Lib-Entwicklung / Forschung:** Submodule/Subtree ok
* **Embedded/offline:** Vendor

---

### 5) **Monorepo**

Alles (mehrere Projekte/Libs) in einem Repo.

**Wann gut:**
Wenn Komponenten stark zusammen entwickelt werden und du atomare Änderungen über mehrere Module brauchst.

**Pros**

* refactorings übergreifend easy
* ein CI-System, eine Versionierung
* keine „cross-repo PRs“

**Cons**

* Repo wird groß
* Zugriff/Rechte/Lebenszyklen schwerer zu trennen
* open-source/externe libs eher unpassend

---

## Entscheidungshilfe (kurz)

* **Ich will Upstream exakt pinnen und gelegentlich updaten:** → **Submodule**
* **Ich will Upstream einklappen, aber updatefähig sein, ohne Submodule-Pain:** → **Subtree**
* **Ich will maximale Einfachheit / offline / kleine Lib:** → **Vendor Snapshot**
* **Ich konsumiere nur, ohne reinzupatchen:** → **vcpkg/Conan/System-Packages**
* **Mehrere interne Projekte werden ständig zusammen geändert:** → **Monorepo**

---

Wenn du magst, sag mir kurz dein Szenario (C++ Lib oder App? externe OSS-Libs oder interne Teams? Repro-Build wichtig?), dann geb ich dir eine konkrete Empfehlung inkl. idealer Ordnerstruktur und CMake-Integration.
