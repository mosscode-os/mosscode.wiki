# Erste Schritte

Diese Seite führt vom Klonen der Repos über den Host-Build und den Simulator bis zur Firmware für das Gerät.

## Voraussetzungen

| Wofür | Was |
| --- | --- |
| Host-Build und Tests | `git`, `cmake`, ein C- und C++-Compiler, `python3` |
| Simulator | SDL2 (`pacman -S sdl2-compat` bzw. `apt install libsdl2-dev`); ohne SDL2 geht `-DMC_BUILD_SIM=OFF` |
| Apps bauen und Sandbox-Tests | `clang` mit dem Ziel `wasm32` und `wasm-ld` (LLVM lld); prüfen mit `clang --print-targets \| grep wasm32` |
| Firmware | ESP-IDF 5.5 (`$IDF_PATH`), Ziel ESP32-S3 |
| Schriften neu erzeugen (selten) | Node.js |

## Repos klonen

Am einfachsten legst du einen Arbeitsordner an, in dem die Repos nebeneinander liegen. Die Skripte der Apps und des Katalogs suchen ihre Nachbarn genau so: `../sdk` bzw. `../../sdk`, `../mosscode/build-host/spore`.

```sh
mkdir mosscode-os && cd mosscode-os
git clone --recurse-submodules https://github.com/mosscode-os/mosscode.git
git clone https://github.com/mosscode-os/sdk.git
git clone https://github.com/mosscode-os/spores.git
mkdir apps && cd apps
git clone https://github.com/mosscode-os/counter.git
git clone https://github.com/mosscode-os/reader.git
git clone https://github.com/mosscode-os/radiolog.git
git clone https://github.com/mosscode-os/40c3-namebadge.git
cd ..
```

Das OS-Repo braucht die Submodule: LVGL, WAMR, Monocypher, MeshCore, RadioLib, Crypto (rweather), base64, M5Unit-NFC (mit M5UnitUnified, M5Utility, M5HAL) und die eingebaute MeshCore-App unter `apps/app_meshcore` (Repo [meshcore-app](https://github.com/mosscode-os/meshcore-app)). In einem Klon ohne `--recurse-submodules` holst du sie nach:

```sh
cd mosscode
git submodule update --init
```

Welches Repo wofür da ist, steht unter [Repos-und-Mitarbeit](Repos-und-Mitarbeit).

## Host-Build und Tests

Der Host-Build übersetzt den OS-Kern mit Host-Ports (Ordner statt SD-Karte, UDP statt LoRa), die Unit-Tests, den Boot-Ablauf, das Werkzeug `spore` und den Simulator.

```sh
cd mosscode
cmake -S host -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
./build-host/mc_host_boot
```

`ctest` führt drei Tests aus: `unit`, `host_boot` und `sim_demo` (die Simulator-Demo, siehe [CI-und-Tests](CI-und-Tests)). Die Schichtregeln prüfst du allein mit:

```sh
python3 tools/check_layers.py
```

## Simulator starten

```sh
./build-host/mc_sim
```

Ein SDL2-Fenster zeigt das E-Paper (480 × 800, 4 Graustufen), die Maus ersetzt den Touch. Alle Optionen und Tasten stehen unter [Simulator](Simulator).

### Mit Demo-Karte und Store

Der Host-Build erzeugt in `build-host/demo-sd/` eine simulierte SD-Karte mit einem signierten Demo-Katalog (`store/`) und einem Beispielbuch (`books/`). Der Schlüssel liegt nur im Build-Ordner. Mit der Karte und dem passenden öffentlichen Schlüssel kannst du im Store Apps installieren:

```sh
./build-host/mc_sim --sd build-host/demo-sd --catalog-key build-host/demo-catalog.key.pub
```

Mit `--demo` läuft ein vorgegebener Ablauf mit simulierten Tipps, der unter anderem den Zähler aus dem Demo-Katalog installiert:

```sh
./build-host/mc_sim --demo --sd build-host/demo-sd --catalog-key build-host/demo-catalog.key.pub
```

Der Demo-Katalog enthält gebaute Kopien der Store-Apps (Zähler, Funkbuch, 40C3_Namebadge) sowie eines Sprach- und eines Tastaturpakets aus `test/store/`.

## Firmware bauen und flashen

```sh
. $IDF_PATH/export.sh
idf.py build
python3 tools/check_layers.py --libs build/esp-idf --nm xtensa-esp32s3-elf-nm
idf.py -p PORT flash monitor
```

Mit `tools/device.sh` geht es kürzer (Standard-`PORT` ist `/dev/ttyACM0`; der Build liegt in `build-device/`):

| Befehl | Wirkung |
| --- | --- |
| `tools/device.sh flash [PORT]` | Firmware bauen und flashen |
| `tools/device.sh log [PORT]` | serielles Log am Bildschirm und in `build-device/logs/<Zeit>.log` |
| `tools/device.sh run [PORT]` | flashen, dann Log |
| `tools/device.sh coredump [PORT]` | Coredump des letzten Absturzes |
| `tools/device.sh backup [PORT]` | ganzen Flash (16 MB) sichern nach `build-device/backup/<Zeit>.bin`, vor dem ersten Flashen |
| `tools/device.sh restore DATEI [PORT]` | eine solche Sicherung zurückschreiben (Werksfirmware) |

Die microSD-Karte (FAT32) bereitet `tools/sd-card.sh MOUNTPUNKT` vor: Es legt den signierten Katalog nach `/store/` (aus `spores/dist/`, mit `--release` aus dem aktuellen Release von [spores](https://github.com/mosscode-os/spores/releases)) und die Testbücher nach `/books/`; auf der Karte wird nichts gelöscht.

Verbindet sich esptool nicht (etwa mit der Werksfirmware), den Download-Modus von Hand wählen: USB-Kabel dran, Ein-Taste halten, bis die rote LED blinkt, dann loslassen.

`PORT` ist die serielle Schnittstelle des Geräts. Die Firmware ist **ungeprüft** auf echter Hardware; geh vor dem ersten Flashen die Checkliste unter [Hardware-PaperMono](Hardware-PaperMono) durch. Sichere vorher die MeshCore-Identität, falls schon eine andere Firmware auf dem Gerät war, und merke dir die Werksfirmware für einen Factory Reset.

Die Partitionstabelle (16 MB Flash) legt zwei OTA-Slots zu je 4 MiB an, dazu NVS, Coredump (64 KiB) und eine Datenpartition `storage` (8000 KiB). OTA-Updates gibt es ab Mosscode 0.38 (siehe [Netz-und-Updates](Netz-und-Updates)); bis Mosscode 0.37 sind sie nicht umgesetzt.

## SD-Karte fürs Gerät

Die Karte muss FAT32 sein. Auf der Karte liegen (Pfade ohne das `/sd` des OS):

| Ordner | Inhalt |
| --- | --- |
| `store/` | Katalog `index.json` mit `index.json.sig` und die `.spore`-Pakete |
| `apps/<id>/` | installierte Apps (legt der Store an) |
| `data/<id>/` | Daten einer App |
| `books/` | Bücher für den Leser (`.epub`, `.txt`) |

Den offiziellen Katalog baust du mit dem Repo `spores` (siehe [Store-und-Spores](Store-und-Spores)). Mehr zu den Ordnern: [Dateien-und-SD-Karte](Dateien-und-SD-Karte).

## Git-Hook aktivieren

Das OS-Repo bringt einen Pre-Push-Hook mit, der die lokale CI startet. Aktiviere ihn einmal pro Klon:

```sh
git config core.hooksPath .githooks
```

Ohne Firmware-Build läuft die CI mit `MC_CI_SKIP_ESP=1 tools/ci.sh`. Mehr dazu unter [CI-und-Tests](CI-und-Tests).

## Eine eigene App ausprobieren

Wie du eine App schreibst, baust und im Simulator im Entwicklermodus testest, steht unter [App-Entwicklung](App-Entwicklung).
