
# ESA3: Erweitertes Snake-Spiel

Semesterprojekt im Modul Objektorientierte Skriptsprachen.

Entwicklung eines erweiterten Snake-Spiels mit Python und PyGame.
Geplant sind verschiedene Schwierigkeitsgrade, Hindernisse,
besondere Items und eine Highscore-Verwaltung.

## Technologien

- Python 3.14
- pygame-ce 2.5.8

## Installation

Das Projekt kann unter macOS und Windows ausgeführt werden.

### macOS

Virtuelle Umgebung erstellen:

```bash
python3 -m venv .venv
```

Virtuelle Umgebung aktivieren:

```bash
source .venv/bin/activate
```

Abhängigkeiten installieren:

```bash
python -m pip install -r requirements.txt
```

### Windows (PowerShell)

Virtuelle Umgebung erstellen:

```powershell
py -3.14 -m venv .venv
```

Virtuelle Umgebung aktivieren:

```powershell
.\.venv\Scripts\Activate.ps1
```

Abhängigkeiten installieren:

```powershell
python -m pip install -r requirements.txt
```

## Spiel starten

Sobald die Anwendung implementiert ist:

```bash
python main.py
```

## Hinweise

Die virtuelle Umgebung .venv wird lokal erstellt
und nicht im Git-Repository gespeichert.

Wir verwenden pygame-ce, das im Python-Code
über `import pygame` eingebunden wird.
