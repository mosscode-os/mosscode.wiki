# Repos und Mitarbeit

Mosscode besteht aus mehreren Repos in der GitHub-Organisation [mosscode-os](https://github.com/mosscode-os); diese Seite nennt alle Repos mit ihrem Zweck, die Ordnerstruktur und die Konventionen für Code, Commits und Dokumentation.

## Alle Repos

| Repo | Zweck | Lizenz |
| --- | --- | --- |
| [mosscode](https://github.com/mosscode-os/mosscode) | das Betriebssystem (ESP-IDF, C), Simulator, Host-Tests, lokale CI, das Werkzeug `spore` | GPL-3.0-or-later mit Zusatzerlaubnis |
| [sdk](https://github.com/mosscode-os/sdk) | SDK für WebAssembly-Apps: Header `mosscode.h`, Mini-Laufzeit, Bau- und Pack-Skripte | MIT |
| [spores](https://github.com/mosscode-os/spores) | Store-Katalog: Verweise auf App-Quellen, Bau- und Signierskript | MIT |
| [counter](https://github.com/mosscode-os/counter) | Store-App „Zähler“ | MIT |
| [reader](https://github.com/mosscode-os/reader) | frühere Store-App „Leser“, ab OS 0.31.0 durch den eingebauten Leser abgelöst | MIT |
| [radiolog](https://github.com/mosscode-os/radiolog) | Store-App „Funkbuch“ | MIT |
| [40c3-namebadge](https://github.com/mosscode-os/40c3-namebadge) | Store-App „40C3_Namebadge“ | MIT (Assets: CC0, OFL, MIT) |
| [meshcore-app](https://github.com/mosscode-os/meshcore-app) | die eingebaute MeshCore-App, im OS als Git-Submodul unter `apps/app_meshcore` | MIT |
| [meshtastic-app](https://github.com/mosscode-os/meshtastic-app) | die künftige Meshtastic-App (in Planung, Konzept in `docs/meshtastic.md` im OS-Repo); kommt als Submodul `apps/app_meshtastic` ins OS | MIT |

Das Wiki gehört zum Repo `mosscode`. Die Aufteilung hat den Grund, dass Katalog-Pull-Requests das OS-Repo nicht berühren und App-Versionen unabhängig vom OS und vom SDK sind (siehe [Versionierung-und-Releases](Versionierung-und-Releases)).

Die Skripte erwarten die Repos nebeneinander in einem Arbeitsordner, siehe [Erste-Schritte](Erste-Schritte):

```
mosscode-os/
  mosscode/  sdk/  spores/
  apps/counter/  apps/reader/  apps/radiolog/  apps/40c3-namebadge/
```

## Ordnerstruktur von `mosscode`

| Ordner/Datei | Inhalt |
| --- | --- |
| `components/mc_*` | OS-Komponenten, eine je Baustein; jede mit `include/`, `src/`, `CMakeLists.txt`; Gerät und Host teilen die Quellen (`port_esp.c`, `port_host.c`) |
| `apps/app_*` | eingebaute C-Apps (`app_clock`, `app_hello`, `app_notes`, `app_settings`, `app_store`; `app_meshcore` ist ein Submodul) |
| `main/` | Boot (`boot.c`), Board-Verdrahtung (`board_papermono.c`), Einstieg (`main.c`), Katalogschlüssel (`mc_catalog_keys.h`) |
| `host/` | CMake für den Host-Build, Host-Boot, Demo-Skripte |
| `sim/` | SDL2-Simulator, simulierter Funk, Echo-Partner |
| `test/host`, `test/wasm`, `test/store`, `test/books` | Unit-Tests, Sandbox-Module, gebaute Store-Apps für die Demo, Beispielbuch |
| `third_party/` | Submodule (LVGL, WAMR, Monocypher, MeshCore, RadioLib, Crypto, base64, M5Unit-NFC mit M5UnitUnified, M5Utility und M5HAL) und `lv_conf.h` |
| `tools/` | `ci.sh`, `check_layers.py` (mit Tests), `art/`, `fonts/`, `spore/` |
| `docs/bringup.md` | Checkliste für die Hardware |
| `.githooks/pre-push` | startet die CI vor dem Push |
| `layers.conf`, `layers.baseline` | Schichtregeln und die Liste bekannter Verstöße |
| `partitions.csv`, `sdkconfig.defaults` | Partitionstabelle und Grundkonfiguration der Firmware |
| `version.txt` | Version des OS |
| `LICENSE`, `LICENSE-EXCEPTION` | Lizenz und Zusatzerlaubnis |
| `STATUS.md` | Stand, offene Aufgaben, Entscheidungen, bekannte Probleme |

Die Ordner der anderen Repos:

| Repo | Aufbau |
| --- | --- |
| `sdk` | `include/mosscode.h`, `lib/mosscode_rt.c`, `tools/build-app.sh`, `tools/pack-app.sh`, `version.txt` |
| `spores` | `apps/<id>/spore.json`, `sdk.txt`, `tools/build.sh` (die Ausgabe `dist/` ist nicht eingecheckt) |
| App-Repos | `app.json`, Quellen (`*.c`), `build.sh`, optional `assets/` und `tools/` |
| `meshcore-app` | `app_meshcore.c`, `include/`, `CMakeLists.txt` (ESP-IDF-Komponente, baut auch für den Host) |

## Konventionen

### Namen und Code

- Komponenten-Präfix `mc_`; Apps liegen unter `apps/`, eine Komponente pro App.
- Eine Code-Basis für Gerät und Host: Jede Komponente hat `port_esp.c` und `port_host.c`, die `CMakeLists.txt` unterscheidet per `ESP_PLATFORM`.
- Vorhandenen Code vor Änderungen lesen und dem bestehenden Stil folgen. Fremdcode wird ohne Warnungen gebaut, eigener Code ohne (`-Wall -Wextra -Werror`).
- Apps binden nur `mc_gate.h`, `mc_caps.h` und `mc_base.h` ein. Die [Schichtregeln](Architektur) gelten für jede neue Komponente: Sie braucht einen Eintrag in `layers.conf`.
- Die Liste der Verstöße in `layers.baseline` darf nur schrumpfen.
- Ändere nur, was für die Aufgabe nötig ist; kein Refactoring nebenbei.
- Neue Abhängigkeiten legst du nicht ohne Absprache an (Beispiel: LittleFS für das Flash-Dateisystem ist als offene Aufgabe vermerkt, weil es eine neue Komponente braucht).
- Nach Änderungen laufen die Tests und die CI, siehe [CI-und-Tests](CI-und-Tests).

### Commits

- Commit-Messages auf **Englisch**, im **Imperativ**, kurze erste Zeile (höchstens etwa 72 Zeichen): `Add canvas and package files for apps (gate ABI 0.12)`.
- Versions-Commits heißen `chore: bump version to X.Y.Z` und bekommen einen annotierten Tag, siehe [Versionierung-und-Releases](Versionierung-und-Releases).
- Standard-Branch ist `main`.
- Keine Secrets, Passwörter oder Schlüsseldateien in Dateien oder Commits; `.env`-Dateien und Zugangsdaten gehören in `.gitignore`. Der geheime Katalogschlüssel liegt nie in einem Repo.

### Dokumentation

- **Doku auf Deutsch, READMEs zweisprachig:** `README.md` ist englisch, `README.de.md` deutsch (beide mitpflegen); `STATUS.md`, dieses Wiki und die Texte der Oberfläche sind deutsch (mit Umlauten); Code, Befehle und Bezeichner bleiben unverändert, Code-Kommentare sind englisch.
- Jedes Repo führt eine **`STATUS.md`** im Root mit aktuellem Stand, offenen Aufgaben, getroffenen Entscheidungen (mit kurzer Begründung) und bekannten Problemen. Sie wird nach abgeschlossenen Arbeitsschritten aktualisiert und knapp gehalten: Erledigtes ohne Auswirkungen fliegt raus (die Historie steht in Git). `STATUS.md` ist eingecheckt.
- Jedes Repo hat eine `README.md`; App-Repos nennen ID, Version, Gate-ABI und Rechte, wie Bauen geht und die Lizenz.
- Dieses Wiki wird bei jeder Änderung an OS, SDK, Apps, Store oder Abläufen mitgepflegt. Es enthält keine lokalen Pfade, keine Zugangsdaten und keine Schlüssel.

### Neue App

1. Neues Repo nach dem Muster eines App-Repos (z. B. [counter](https://github.com/mosscode-os/counter)).
2. App wie unter [App-Entwicklung](App-Entwicklung) bauen und im Simulator testen.
3. Für den Store: Pull Request im Repo `spores` mit `apps/<id>/spore.json` ([Store-und-Spores](Store-und-Spores)). Apps mit `LORA_TX`, `SECRETS` oder `BACKGROUND` brauchen ein menschliches Review.

### Neue Funktion im OS

- Neue Gate-Funktionen brauchen: Eintrag in der Ops-Tabelle mit ihrem Recht, Gate-ABI-Minor erhöhen, Struktur-Größen für WebAssembly mit `_Static_assert` festhalten, den Import im WASM-Host und im SDK-Header ergänzen, Tests (Unit und, wenn der Import neu ist, Sandbox) und diese Wiki-Seiten ([Gate-und-Capabilities](Gate-und-Capabilities), [SDK-Referenz](SDK-Referenz)).
- Neue Mesh-Strukturen: lieber neue Strukturen und neue Ops als Änderungen an bestehenden, weil deren Größen WebAssembly-ABI sind (Beispiel: `mc_gate_mesh_message_ex_t` enthält die alte Struktur).

## Hilfreiche Einstiege

| Ich will … | Seite |
| --- | --- |
| das System verstehen | [Architektur](Architektur) |
| bauen, testen, ausprobieren | [Erste-Schritte](Erste-Schritte), [Simulator](Simulator) |
| eine App schreiben | [App-Entwicklung](App-Entwicklung) |
| den Stand und offene Aufgaben sehen | [Roadmap-und-Status](Roadmap-und-Status) |
