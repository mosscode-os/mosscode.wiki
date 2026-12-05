# CI und Tests

Die CI von Mosscode läuft **nur lokal**: `tools/ci.sh` prüft Schichten, baut und testet auf dem Host (auch mit Sanitizern) und baut die Firmware; diese Seite beschreibt die Schritte, die Parallelität, den Pre-Push-Hook und die Testarten.

Es gibt bewusst keinen GitHub-Workflow. Ein Git-Hook startet die CI vor jedem Push; sie dauert rund 2 Minuten.

## `tools/ci.sh`

```sh
tools/ci.sh                    # alle Schritte
MC_CI_SKIP_ESP=1 tools/ci.sh   # ohne Firmware-Build
```

Die Ausgabe geht nach `build-ci/`. Bei einem fehlgeschlagenen Schritt druckt das Skript die letzten 60 Zeilen seines Logs und bricht ab. Hat der Arbeitsbaum uncommittete Änderungen, weist es darauf hin: Die CI prüft die Dateien auf der Platte.

### Schritte

| Schritt | Was |
| --- | --- |
| layer check (sources) | `python3 tools/check_layers.py`, siehe [Architektur](Architektur) |
| layer checker tests | `python3 -m unittest tools/test_check_layers.py` |
| text table generator tests | `python3 -m unittest tools/lang/test_gen_strings.py` |
| test language pack matches the tables | `check_pack.py` prüft das Testpaket `test/store/lang-pl` gegen alle Tabellen: unbekannte Schlüssel oder abweichende Platzhalter fallen auf, wenn ein Text umbenannt wird |
| text tables up to date | `gen_strings.py --check` über alle `strings.tsv`: die eingecheckten `<table>.h/.c` müssen zum Generator passen und die Platzhalter in Deutsch und Englisch gleich sein, siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) |
| host build and tests | CMake-Build im Host-Modus und `ctest` (ohne `sim_demo`) |
| host build and tests with ASan/UBSan | derselbe Build mit `-fsanitize=address,undefined`, Fehler brechen ab |
| host build and tests with TSan | derselbe Build mit `-fsanitize=thread` |
| simulator demo with ASan/UBSan | die Simulator-Demo im ASan/UBSan-Build (im Hintergrund) |
| simulator demo with TSan | die Simulator-Demo im TSan-Build (im Hintergrund) |
| esp32s3 build and symbol check | Firmware mit ESP-IDF bauen **und** danach die Symbolprüfung (`check_layers.py --libs … --nm xtensa-esp32s3-elf-nm`), im Hintergrund |

Der Firmware-Build und die Symbolprüfung sind verkettet (`&&`): Ein kaputter Firmware-Build lässt die CI scheitern. Vorher zählte nur die Symbolprüfung, und ein kaputter Build fiel nicht auf. ESP-IDF wird unter `$IDF_PATH` oder `~/esp/esp-idf` gesucht (`export.sh`).

### Parallelität

Die Demo läuft nur mit Sanitizern, **einmal mit ASan/UBSan und einmal mit TSan, nebeneinander**, jede auf eigenem simuliertem Funk (`MC_SIM_RADIO_PORT`, Ports 47801 und 47802), und **parallel zum Firmware-Build**. Die Schritte davor laufen nacheinander. Die Demo wartet nicht feste Zeiten, sondern bis alle Apps auf Ereignisse warten und das Panel fertig ist; das hält die Gesamtzeit bei rund 2 Minuten.

## Pre-Push-Hook

Der Hook `.githooks/pre-push` startet `tools/ci.sh` vor jedem Push. Einmal pro Klon aktivieren:

```sh
git config core.hooksPath .githooks
```

- **Tags ohne CI:** Der Hook bekommt von Git je Ref eine Zeile (`<lokaler Ref> <sha> <entfernter Ref> <sha>`). Zeigen **alle** Refs auf Tags (`refs/tags/*`), überspringt er die CI („pre-push: only tags, CI skipped“). So braucht `git push --tags` nach dem Versions-Bump keinen zweiten Lauf; der Branch-Push davor hat die CI schon bestanden. Sobald ein Ref kein Tag ist, läuft die CI.
- Nur im Notfall überspringst du den Hook mit `git push --no-verify`.

Wie Tags und Versions-Bumps zusammenhängen: [Versionierung-und-Releases](Versionierung-und-Releases).

## Testarten

### Unit-Tests (`unit`)

Das Programm `mc_tests` (Quellen in `test/host/`, ein eigener kleiner Rahmen in `mc_test.h`) prüft die Komponenten einzeln und gemeinsam:

| Bereich | Dateien |
| --- | --- |
| Basis | `test_base.c`, `test_caps.c`, `test_json.c`, `test_mem.c`, `test_tasks.c`, `test_settings.c` |
| Gate und Shell | `test_gate.c`, `test_shell.c`, `test_crash.c`, `test_notify.c` |
| Dienste | `test_services.c`, `test_display.c`, `test_power.c`, `test_alarm.c`, `test_fs.c` |
| Pakete und Store | `test_spore.c` (auch `strings.txt` und Sprachpakete), `test_pkg.c`, `test_pkg_util.c` |
| Sprachen und Tastaturen | `test_lang.c`, `test_kbd.c` (Parser, Layouts, Auswahl); ein Tastaturtest in `test_shell.c` |
| WebAssembly | `test_wasm.c` mit den Sandbox-Modulen |
| MeshCore | `test_mesh.cpp`: zwei Knoten im Host-Test, Test-Server für Anmelden, Status, Telemetrie, Regionen, Konsole und Raum-Beiträge |
| NFC | `test_nfc.c` (Dienst, NDEF-Bibliothek, simulierte Karten); die Demo bedient die App, siehe [NFC](NFC) |
| Meshtastic | `test_crypto`, `test_mtastic_wire` (mit einem echten PKI-Paket aus der Test-Suite der Firmware), `test_mtastic_service` (Dienst gegen einen nachgebauten zweiten Knoten), siehe [Meshtastic](Meshtastic) |

### Sandbox-Tests (`test/wasm`)

Kleine WebAssembly-Module, die mit `clang` gebaut werden, wenn es das Ziel `wasm32` hat (sonst übersprungen). Jedes prüft eine Eigenschaft der Sandbox:

| Modul | Prüft |
| --- | --- |
| `sandbox.c` | Zeiger außerhalb der 64 KiB werden abgelehnt, nicht verfolgt |
| `imports.c` | alle Importe aus Gate-ABI 0.8 und 0.12 lassen sich linken, ungültige Zeiger werden abgelehnt, ohne Rechte verweigert das Gate |
| `trap.c` | ein Trap in der App lässt das OS am Leben (zählt als Absturz) |
| `bad_str.c` | ein String außerhalb des Speichers bricht die App ab |
| `big.c` | Wachsen des Speichers über die Quote scheitert |
| `ignore_quit.c` | eine App, die `QUIT` ignoriert, wird nach der Frist zwangsbeendet |
| `spin.c` | eine Endlosschleife ohne OS-Aufruf lässt sich beenden (WAMR mit Thread-Manager) |

Ein defektes Modul und die Speicherquote werden ebenfalls geprüft. Siehe [Gate-und-Capabilities](Gate-und-Capabilities).

### Host-Boot (`host_boot`)

`mc_host_boot` fährt den Boot-Ablauf ohne Fenster und Panel durch.

### Simulator-Demo (`sim_demo`)

Der Test `sim_demo` startet `mc_sim --demo --headless` auf einer frischen Demo-Karte und einen `mc_mesh_echo`-Partner. Die Demo bedient alle Apps per simulierten Tipps und schlägt fehl, wenn ein Element nicht gefunden wird oder eine Seite leer bleibt (zum Beispiel prüft `expect_visible`, dass nach einer weit gescrollten Seite die neue Seite am Anfang beginnt). Dazu gehört der Sprachwechsel: Die Demo wechselt auf Englisch, installiert das Testpaket `test/store/lang-pl` (Polnisch) aus dem Demo-Katalog, prüft polnischen Text und die Schrift und wechselt zurück auf Deutsch. Sie hält außerdem die Gerätetaste bei gezeigtem Namensschild (das Schild bleibt stehen) und führt alle Schritte des Gerätetests aus (auch NFC mit einer simulierten Karte), samt Prüfung, dass eine gespiegelte X-Achse erkannt wird. Mehr: [Simulator](Simulator).

### Schichtprüfung

`check_layers.py` hat eigene Tests (`tools/test_check_layers.py`). Siehe [Architektur](Architektur).

## Lokal ausführen

| Ziel | Befehl |
| --- | --- |
| alle Host-Tests | `ctest --test-dir build-host --output-on-failure` |
| nur die Unit-Tests | `./build-host/mc_tests` |
| nur die Demo | `ctest --test-dir build-host --output-on-failure -R sim_demo` |
| Demo auf eigenem Funk-Port | `MC_SIM_RADIO_PORT=47801 ctest --test-dir build-host -R sim_demo` |
| Schichten | `python3 tools/check_layers.py` |

## Was die CI nicht prüft

Die CI läuft ohne Hardware. Treiber, Zeiten, Aussehen auf dem echten Panel, Akku, Funkreichweite und alles aus der Bring-up-Liste prüft sie nicht; das steht unter [Hardware-PaperMono](Hardware-PaperMono).
