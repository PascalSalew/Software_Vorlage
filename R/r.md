# R


## **Definition: Was ist R?**

**R** ist eine freie, Open-Source-Programmiersprache und Entwicklungsumgebung, die speziell für **statistische Datenanalyse**, **grafische Datenvisualisierung** und **wissenschaftliches Rechnen** entwickelt wurde.
Sie bietet eine riesige Sammlung an Methoden für **Statistik**, **Machine Learning**, **Datenmanipulation**, **Simulation**, **Modellierung** und **grafische Aufbereitung**.

R wird von Forschern, Datenanalysten, Ingenieuren und Wissenschaftlern genutzt, weil es:

* eine **umfangreiche Paketlandschaft** besitzt (über 20.000 Pakete auf CRAN),
* hochqualitative **Grafiken und Diagramme** erzeugen kann,
* sich ideal für **reproduzierbare Analysen** eignet (z. B. mit R Markdown/Quarto),
* durch seine Community und akademische Wurzeln ständig weiterentwickelt wird.

R läuft auf Windows, macOS und Linux und ist eng mit Werkzeugen wie **RStudio**, **Python**, **C/C++**, **SQL** und **Quarto** integrierbar.


## 1) Pakete in R: installieren, laden, updaten, entfernen

### Installieren (CRAN)

```r
install.packages("ggplot2")
install.packages(c("dplyr", "tidyr"))
```

### Laden / attachen

```r
library(ggplot2)   # Standard
require(dplyr)     # ähnlich, gibt TRUE/FALSE zurück
```

### Paket nur für einen Aufruf nutzen (ohne attach)

```r
ggplot2::ggplot(data, aes(x, y))
dplyr::filter(df, x > 0)
```

**Best practice:** In Scripts eher `pkg::fun()` nutzen → weniger Namenskonflikte.

### Update aller Pakete

```r
update.packages(ask = FALSE)
```

### Entfernen

```r
remove.packages("ggplot2")
```

### Installieren aus GitHub

```r
install.packages("remotes")
remotes::install_github("tidyverse/ggplot2")
```

### Bioconductor (Bio-Pakete)

```r
install.packages("BiocManager")
BiocManager::install("DESeq2")
```

### Paket-Version checken

```r
packageVersion("ggplot2")
```

### Was ist installiert?

```r
installed.packages()[, c("Package", "Version")]
```

### Hilfe / Doku

```r
?lm
help("lm")
vignette("dplyr")     # lange Tutorials
```

### Typische Probleme

* **Konflikte** (z.B. `filter()` aus stats vs dplyr):

  ```r
  dplyr::filter(...)
  conflicts()
  ```
* **Library path** anschauen/setzen:

  ```r
  .libPaths()
  .libPaths("R/library")  # selten nötig
  ```

---

## 2) Reproduzierbare Paket-Umgebungen (wie Python venv)

### `renv` (Standard in R-Projekten)

**Einmal pro Projekt:**

```r
install.packages("renv")
renv::init()
```

**Pakete wie gewohnt installieren; dann Snapshot speichern:**

```r
install.packages("ggplot2")
renv::snapshot()
```

**Projekt auf anderem Rechner wiederherstellen:**

```r
renv::restore()
```

**Warum?**

* speichert Paket-Versionen in `renv.lock`
* andere Leute / du in 6 Monaten bekommen exakt dieselbe Umgebung

### Schneller Paket-Installer `pak` (optional, aber nice)

```r
install.packages("pak")
pak::pkg_install(c("dplyr", "ggplot2"))
```

---

## 3) Projekte „korrekt“ handhaben

### Grundregel

**Nie** mit hartem `setwd("C:/...")` in Scripts arbeiten.
Stattdessen: **Projekt-Root + relative Pfade**.

### RStudio-Projekte (`.Rproj`)

* `File → New Project → New Directory → New Project`
* öffnet ein Projekt in eigenem Root
* Standard-Arbeitsverzeichnis = Projektordner

### Root sicher referenzieren mit `here`

```r
install.packages("here")
library(here)

here()                      # zeigt Root
read.csv(here("data", "raw.csv"))
```

### Projektstruktur (bewährtes Minimal-Layout)

```
myproject/
 ├─ myproject.Rproj
 ├─ renv.lock
 ├─ R/            # Funktionen
 ├─ scripts/      # Analysen/Workflows
 ├─ data/
 │   ├─ raw/
 │   └─ processed/
 ├─ outputs/
 ├─ reports/      # Quarto/Rmd
 └─ README.md
```

### Funktionen vs. Scripts

* **`R/`**: nur Funktionen (wiederverwendbar)
* **`scripts/`**: Ablauf / Analyse (nutzt Funktionen)

Beispiel:

```r
# R/modeling.R
fit_model <- function(df) lm(y ~ x1 * x2, data = df)
```

```r
# scripts/01_fit.R
source(here("R", "modeling.R"))
m <- fit_model(df)
```

### Projekt-Start-Setup in `scripts/00_setup.R`

```r
library(here)
library(dplyr)
library(ggplot2)

set.seed(123)
```

Dann am Anfang jedes Scripts:

```r
source(here("scripts", "00_setup.R"))
```

### Session / Versionsinfos dokumentieren

```r
sessionInfo()
renv::status()
```

### Git + R: `.gitignore` sinnvoll

Typisch ignorieren:

```
.Rhistory
.RData
.Rproj.user/
renv/library/
outputs/
data/processed/
```

---

## 4) Berichte & Pipelines (kurz)

### Quarto / R Markdown

```r
# R Markdown
rmarkdown::render("reports/report.Rmd")

# Quarto (falls installiert)
quarto::quarto_render("reports/report.qmd")
```

### Pipeline-Management (wenn Projekte größer werden)

* **targets** (moderner Standard)

  ```r
  install.packages("targets")
  ```

  Macht Analysen automatisch reproduzierbar und cached Ergebnisse.

---

## 5) Mini-Spickzettel: „Was nehme ich wann?“

* **Einfaches Script, kleines Projekt:**
  `.Rproj`, `here`, `library()`, relative Pfade
* **Projekt für Team / langfristig:**
  `renv::init()` + `renv::snapshot()`
* **Viele Steps / teure Berechnungen:**
  `targets` für saubere Pipelines
* **Namenskonflikte nerven:**
  `pkg::fun()` statt `library(pkg)`

---

Wenn du willst, kann ich dir als nächstes eine kleine **DOE-Projekt-Template-Ordnerstruktur + Start-Scripts** bauen (mit `renv`, `here`, `targets`, ANOVA-Workflow), die du nur noch kopierst.
