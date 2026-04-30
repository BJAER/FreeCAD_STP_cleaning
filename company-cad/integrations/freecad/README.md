# FreeCAD-Integration: CompanyCAD Hub

Dieses Verzeichnis ist der FreeCAD-seitige Adapter für den CompanyCAD Hub.

## Wichtige Hinweise

- Dieses Verzeichnis ist aus FreeCADs Sicht **schreibgeschützt** – es fügt keinen FreeCAD-Code hinzu
- Die vollständige Hub-Applikation befindet sich im QCAD-Repository unter `company-cad/apps/cad-hub/`
- FreeCAD wird vom Hub **nur als externer Prozess** gestartet
- Es werden **keine** FreeCAD-Quelldateien verändert

## Integrationsstrategie

Der CompanyCAD Hub integriert FreeCAD **ausschließlich als externen Prozess**:

```
CompanyCAD Hub (Tauri 2 + React)
  └── ProcessLauncher.openInFreeCAD(projektPfad, dateiPfad)
       └── Tauri-Command: launch_tool(freecad_executable, dateiPfad)
            └── OS: FreeCAD /pfad/zur/datei.FCStd  (externer Prozess)
```

## FreeCAD-Lizenz

FreeCAD steht unter **LGPL 2.1+**.

Alle FreeCAD-Lizenzdateien bleiben unverändert:
- `LICENSE` (LGPL 2.1+)
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `SECURITY.md`

Für die vollständige Lizenzanalyse: `QCAD-Repo/company-cad/docs/licensing/license-risk.md`

## Voraussetzungen für den Hub

- FreeCAD separat installieren (nicht im Hub gebündelt)
- Pfad eintragen: `~/.config/companycad/config.json → tools.freecad_executable`
- Unterstützte Dateiformate: `.FCStd`, `.step`, `.stp`, `.iges`, `.brep`, `.stl`

## Programmstandorte

| Betriebssystem | Typischer Pfad |
|----------------|----------------|
| Linux | `/usr/bin/freecad` |
| Linux (AppImage) | `./FreeCAD-*.AppImage` |
| Windows | `C:\Program Files\FreeCAD 0.21\bin\FreeCAD.exe` |
| macOS | `/Applications/FreeCAD.app/Contents/MacOS/FreeCAD` |

## Inhalt dieses Verzeichnisses

| Datei | Beschreibung |
|-------|-------------|
| `README.md` | Diese Datei |
| `launch-notes.md` | CLI-Referenz und Startparameter |
