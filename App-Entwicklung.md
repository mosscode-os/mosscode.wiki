# App-Entwicklung

Diese Seite führt Schritt für Schritt durch eine eigene WebAssembly-App: SDK, `app.json`, bauen, packen, im Simulator testen und in den Store bringen.

Eine App ist freistehendes C (ohne libc), das nach `wasm32` übersetzt wird. Sie läuft im OS in einer Sandbox (WAMR) und spricht nur über die Funktionen aus `mosscode.h` mit dem System. Die Funktionen stehen in der [SDK-Referenz](SDK-Referenz).

## 1. Voraussetzungen

- `clang` mit dem Ziel `wasm32` und `wasm-ld` (LLVM lld). Ein WASI-SDK brauchst du nicht. Prüfen: `clang --print-targets | grep wasm32`.
- Das [SDK](https://github.com/mosscode-os/sdk) (`include/mosscode.h`, `lib/mosscode_rt.c`, `tools/`).
- Das Werkzeug `spore` aus dem OS-Repo zum Packen. Es entsteht beim Host-Build von `mosscode` (siehe [Erste-Schritte](Erste-Schritte)):

```sh
cd mosscode && cmake -S host -B build-host && cmake --build build-host --target spore
```

Lege die Repos nebeneinander, wie unter [Erste-Schritte](Erste-Schritte) beschrieben: Die Skripte suchen `../sdk` und `../mosscode/build-host/spore`. Sonst setzt du `MOSSCODE_SDK` bzw. `SPORE`.

## 2. Projektordner

Der Ordner einer App enthält:

```
meine-app/
  app.json        Manifest
  meine-app.c     Quellen (alle *.c im Ordner werden übersetzt)
  assets/         optional: Dateien, die ins Paket kommen (z. B. strings.txt)
  build.sh        optional: ruft das SDK auf (Vorlage: ein App-Repo)
```

## 3. Die kleinste App

```c
#include "mosscode.h"

MC_APP_MAIN
{
    mc_ui_id_t title, value, plus;
    if (mc_ui_add(MC_UI_ROOT, MC_UI_HEADING, "Klicks", &title) != MC_OK) {
        return MC_OK; /* kein Display: sinnvoll weiterarbeiten oder enden */
    }
    mc_ui_add(MC_UI_ROOT, MC_UI_BIG, "0", &value);
    mc_ui_add(MC_UI_ROOT, MC_UI_BUTTON, "+1", &plus);

    int32_t count = 0;
    char text[12];
    for (;;) {
        mc_ui_event_t ev;
        mc_err_t err = mc_ui_next_event(&ev, MC_UI_WAIT_FOREVER);
        if (err != MC_OK || ev.kind == MC_UI_EV_QUIT) {
            return MC_OK;
        }
        if (ev.kind == MC_UI_EV_CLICK && ev.id == plus) {
            count++;
            mc_ui_set_text(value, mc_itoa(count, text));
        }
    }
}
```

`MC_APP_MAIN` exportiert die eine Funktion `app_main`, die das OS aufruft. Die App baut ihren Widget-Baum, holt Ereignisse aus ihrer Warteschlange und kehrt bei `MC_UI_EV_QUIT` zurück. Als Vorbild für den Einstieg dient der [Zähler](https://github.com/mosscode-os/counter).

## 4. `app.json` – alle Felder

```json
{
  "id": "de.example.klicks",
  "name": "Klicks",
  "version": "0.1.0",
  "os_min": "0.1",
  "caps": [],
  "psram_kib": 80,
  "icon": "list",
  "category": "Werkzeuge",
  "description": "Zählt Klicks."
}
```

| Feld | Pflicht | Inhalt und Prüfung |
| --- | --- | --- |
| `id` | ja | umgekehrter Domainname; Kleinbuchstaben, Ziffern, `.`, `_`, `-`; beginnt mit einem Buchstaben; kein `..`; höchstens 63 Zeichen; darf **nicht** mit `os.` beginnen (das gehört dem System). Der Ordner der App auf der Karte heißt genauso |
| `name` | ja | Anzeigename, höchstens 31 Byte, ohne Steuerzeichen (z. B. Zeilenumbruch) |
| `version` | ja | `MAJOR.MINOR.PATCH`, ohne führende Nullen und ohne Zusatz, höchstens 15 Zeichen |
| `os_min` | ja | kleinste Gate-ABI als `MAJOR.MINOR`, z. B. `"0.1"` (siehe unten) |
| `psram_kib` | ja | Speicherquote in KiB, 16 bis 4096; muss Modul und die 64 KiB linearen Speicher abdecken |
| `caps` | nein | Liste der Rechte (Namen aus [Gate-und-Capabilities](Gate-und-Capabilities)), höchstens 16, ohne Doppelte; ein unbekannter Name macht die App ungültig |
| `entry` | nein | Modul im Paket, Standard `app.wasm`; kein `/`, nicht `app.json`, beginnt nicht mit `.` |
| `stack_kib` | nein | Stack des App-Tasks, 4 bis 64, Standard 8; das OS nimmt für WebAssembly-Apps mindestens 16 |
| `data_kib` | nein | Platz für den Datenordner auf der SD-Karte in KiB, Standard 65536 (64 MiB), höchstens 4 GiB (ab Mosscode 0.37); darüber liefert Schreiben `MC_ERR_QUOTA`, siehe [Dateien-und-SD-Karte](Dateien-und-SD-Karte) |
| `refresh` | nein | `text` (Standard) oder `image`; wird geprüft, hat aber heute **keine Wirkung** (siehe [Display-und-E-Paper](Display-und-E-Paper)) |
| `icon` | nein | Name eines Symbols für den Startbildschirm (Liste unten); unbekannte Namen werden ignoriert, dann zeigt das OS den ersten Buchstaben des Namens |
| `category` | nein | Kategorie für den Store, höchstens 23 Byte |
| `description` | nein | Beschreibung für den Store, höchstens 199 Byte |
| `i18n` | nein | Name und Beschreibung in anderen Sprachen: `{"en": {"name": "…", "description": "…"}}` (ab Gate-ABI 0.14), siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) |

Die Datei darf höchstens 4096 Byte groß sein und muss gültiges JSON ohne doppelte Schlüssel sein.

**Symbole (`icon`):** `list`, `settings`, `home`, `image`, `mail`, `bell`, `edit`, `wifi`, `gps`, `call`, `folder`, `refresh`, `file`, `clock`, `book`, `sliders`, `tower`, `smile`, `comment`, `user`, `search`, `seedling`, `leaf`, `info`, `star`, `lock`.

**Gate-ABI und `os_min`:** Trage die kleinste Version ein, deren Funktionen du nutzt:

| Du nutzt … | `os_min` |
| --- | --- |
| Widgets bis zum Eingabefeld, Speicher, Zeit, Mitteilungen | `"0.1"` |
| Dateien und `MC_UI_PAGE` | `"0.4"` |
| System, Wecker, Mesh, Funk lesen | `"0.8"` |
| Widgets aus 0.10 (Karte, Sprechblase, …), `mc_ui_set_icon` | `"0.10"` |
| Canvas und Dateien im Paket | `"0.12"` |
| Sprachen (`mc_text`, `mc_lang_get`) | `"0.14"` |
| `MC_UI_TEXTAREA` (mehrzeiliges Eingabefeld) | `"0.20"` |
| Bilder aus Dateien, `mc_ui_set_image`, Tab-Leiste `MC_UI_TABS`, Mesh-Funktionen aus 0.9 bis 0.11 | `"0.21"` |
| `mc_time_set`, `mc_text_n`, `mc_fs_usage`, Energie, Funk, Entwicklermodus, Store, Sprache, Tastatur und Anzeige als WebAssembly-Importe | `"0.22"` |

Das OS blendet Apps mit zu hohem `os_min` im Store aus und startet sie nicht.

## 5. Bauen

```sh
../sdk/tools/build-app.sh build/app.wasm meine-app.c
```

Das Skript ruft `clang` mit diesen Einstellungen auf: `--target=wasm32 -O2 -std=c11 -ffreestanding -nostdlib -Wall -Wextra -Werror`, hängt die Mini-Laufzeit `lib/mosscode_rt.c` an und legt **einen** Speicherblock von 64 KiB fest (`--initial-memory=65536 --max-memory=65536`), davon 8 KiB Stack (`-z stack-size=8192`). Warnungen sind Fehler.

Code, der schon beim Laden des Moduls liefe, lehnt das OS ab: eine WASM-Startfunktion (Abschnitt `start`) und die Exporte `__wasm_call_ctors`, `__post_instantiate` und `_initialize`. Solcher Code liefe, bevor das OS die App beenden kann. Das Skript erzeugt keinen davon; exportiere sie auch nicht selbst. Konstruktoren (`__attribute__((constructor))`) gibt es daher nicht – alles beginnt in `app_main`.

## 6. Packen

```sh
../sdk/tools/pack-app.sh meine-app build/
# -> build/de.example.klicks-0.1.0.spore
```

`pack-app.sh` baut die App und packt `app.json`, das Modul und alle Dateien aus `assets/` mit dem Werkzeug `spore` in ein `<id>-<version>.spore` (ein ZIP ohne Kompression, siehe [Store-und-Spores](Store-und-Spores)). Ein Paket hat höchstens 16 Einträge (mit `app.json` und Modul), Namen aus `[A-Za-z0-9._-]`; das OS merkt sich bis zu 8 Dateien aus `assets/` (Namen bis 47 Zeichen). Mit `spore info PAKET` siehst du das Manifest eines Pakets.

## 7. Im Simulator testen (Entwicklermodus)

Im Entwicklermodus lädt das OS auch Apps **ohne Signatur**, entpackt oder als Paket. Eine entpackte App ist ein Ordner mit `app.json` und Modul:

```sh
mkdir -p sd/apps/de.example.klicks
cp meine-app/app.json sd/apps/de.example.klicks/
../sdk/tools/build-app.sh sd/apps/de.example.klicks/app.wasm meine-app/meine-app.c
cp -r meine-app/assets sd/apps/de.example.klicks/   # nur wenn die App Assets hat
../mosscode/build-host/mc_sim --sd sd
```

Dann im Simulator **Einstellungen → Entwicklermodus** einschalten. Die App erscheint auf dem Startbildschirm. Wichtig:

- Der Ordnername unter `apps/` muss die `id` aus `app.json` sein.
- Das OS prüft beim Einlesen den Hash des Moduls und liest es beim Start noch einmal; ändert sich das Modul danach, startet die App nicht. Nach einem neuen Build schaltest du den Entwicklermodus aus und wieder an (das liest `apps/` neu ein) oder startest den Simulator neu. Laufende Apps werden nicht ersetzt.
- Im Store erscheint eine solche App unter „Meine Apps“; in ihren Details steht „(ohne Signatur)“.
- Das Log des Simulators nennt jeden abgelehnten Aufruf (`<app>: <op> denied, missing <RECHT>`) und Ablehnungsgründe beim Einlesen.

Auf dem Gerät gehen die Pakete über die SD-Karte, im Entwicklermodus ebenfalls entpackt. `spore push` (aufs Gerät laden) und `spore run` (Simulator mit der App) gibt es noch nicht.

## SDK-Werkzeuge (ab SDK 0.16)

| Skript | Wirkung |
| --- | --- |
| `tools/new-app.sh ID [DIR] [NAME]` | legt eine App aus der Vorlage an (`app.json`, `app.c`, `assets/strings.txt` mit Mehrzahl-Beispiel) |
| `tools/run-app.sh APPDIR [Simulator-Optionen]` | baut die App und startet sie im Simulator auf einer simulierten Karte im Entwicklermodus (Optionen `--devmode`, `--open ID`; mit `--headless --screenshot DATEI` entsteht ein Bild, dann endet der Simulator) |
| `tools/push-app.sh APPDIR KARTE` | legt die App entpackt auf eine eingehängte microSD-Karte (Entwicklermodus auf dem Gerät nötig) |

## Rust (ab SDK 0.17)

Apps lassen sich auch in Rust schreiben: Crate `rust/mosscode` im SDK (`no_std`, ohne Allokator, Makro `mosscode::app!(main)`, Panik = Trap; Funktionen siehe [SDK-Referenz](SDK-Referenz)). Beispiel: `rust/examples/zaehler` (Zähler, etwa 10 KB). Gebaut wird mit `tools/build-rust-app.sh` für das Ziel `wasm32v1-none` (Arch: Paket `rust-wasm`, sonst `rustup target add wasm32v1-none`); `run-app.sh`, `push-app.sh` und `pack-app.sh` erkennen eine `Cargo.toml`. Es gelten die Regeln wie bei C: 64 KiB Speicher, 8 KiB Stack, kein Heap. Grund für `wasm32v1-none`: `wasm32-unknown-unknown` erzeugt seit Rust 1.82 Erweiterungen (Referenztypen u. a.), die der Interpreter des OS nicht eingeschaltet hat.

## Texte übersetzen

Statt Texte fest in den Code zu schreiben, legst du sie in `assets/strings.txt` ab, ein Abschnitt je Sprache (`[de]`, `[en]`, …) mit Zeilen `schlüssel=Text`. In der App holst du sie mit `mc_tr("schlüssel")` (liefert den Text in der aktiven Sprache; 8 Puffer wechseln reihum) und setzt Zahlen mit `mc_text_fmt` und den Platzhaltern `{1}` bis `{9}` ein. Name und Beschreibung für den Store stehen im Feld `i18n` der `app.json`. Wechselt der Nutzer die Sprache, beendet das OS die App und startet sie neu. `spore pack` prüft `strings.txt`. Alles Weitere, auch Sprachpakete: [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen).

## Regeln für Apps

| Regel | Warum und wie |
| --- | --- |
| **64 KiB Speicher** | ein Block; davon 8 KiB Stack. Daten in globale oder lokale Variablen |
| **Kein Heap** | es gibt kein `malloc`; Puffer sind statisch |
| **Keine libc, kein WASI** | nur die Mini-Laufzeit: `memcpy`, `memmove`, `memset`, `strlen`, `mc_itoa`, `mc_strlcat` |
| **Strukturen** | das OS kopiert sie byteweise; ihre Größen sind ABI und im Header mit `_Static_assert` geprüft. Keine eigenen Annahmen über Strukturen |
| **Ereignisse** | mit `mc_ui_next_event` abholen; ab Mosscode 0.38 kommt beim Verlassen nicht mehr sofort `QUIT`: wer dann speichern will, reagiert auf `MC_UI_EV_BACKGROUND`. Auf `MC_UI_EV_QUIT` zügig aus `app_main` zurückkehren (nach 3 s beendet das OS die App hart, das zählt als Absturz) |
| **Kein Display** | UI-Funktionen liefern `MC_ERR_NOT_SUPPORTED`; die App soll dann sinnvoll weiterarbeiten oder enden |
| **Rechte prüfen** | Fehlt ein Recht, liefern Funktionen `MC_ERR_DENIED`. Trage jedes genutzte Recht ins Manifest ein |
| **Refreshs sparen** | jede sichtbare Änderung kostet einen E-Paper-Refresh. Ändere nur, was sich geändert hat, und frage Daten selten ab (das Funkbuch fragt alle 2 s). Zähler nicht jede Sekunde ändern |
| **Höchstens 64 Widgets** | je Seite (bis Gate-ABI 0.15: 48); nicht mehr gebrauchte Widgets mit `mc_ui_remove` entfernen |
| **Speichern** | über `mc_kv_get/set` (Schlüssel 1–15 Zeichen) oder Dateien im eigenen Ordner (Recht `SD`) |
| **Hintergrund** | nur mit dem Recht `BACKGROUND`; sonst beendet das OS die App, wenn der Nutzer sie verlässt (ab Mosscode 0.38 pausiert es sie stattdessen, siehe [Architektur](Architektur)) |
| **Absturz** | ein Trap oder erzwungenes Ende zählt als Absturz; zwei Abstürze in drei Boots schalten den Hintergrundbetrieb der App ab (abgesicherter Modus) |

## Sandbox-Garantien

- Jeder Zeiger, den die App übergibt, wird gegen ihren Speicher geprüft. Ein ungültiger Zeiger liefert `MC_ERR_INVALID_ARG`, kein Absturz. Strings und Puffer, die WAMR selbst prüft, brechen bei einem Verstoß die App ab.
- Jeder Aufruf wird gegen die Rechte im Manifest geprüft.
- Der Speicher der App wird gegen die Quote geprüft.
- Auch eine App in einer Endlosschleife ohne OS-Aufruf lässt sich beenden.

## 8. In den Store bringen

1. Jede App bekommt ein **eigenes Repo** (Vorlage: [counter](https://github.com/mosscode-os/counter)) mit `app.json`, Quellen, optional `assets/`, `build.sh`, `README.md`, `STATUS.md` und `LICENSE`. Die App-Version ist die Version des Repos: Trage sie in `app.json` ein und setze einen Tag `vX.Y.Z`.
2. Im Katalog-Repo [spores](https://github.com/mosscode-os/spores) legst du `apps/<id>/spore.json` an: Repo (`source`), der **volle Commit-Hash** des Versions-Tags (`commit`) und der Pfad zur App im Repo (`path`). Der Ordnername unter `apps/` muss die `id` der App sein.
3. `tools/build.sh --check` baut und prüft alles, ohne zu signieren. Das ist die Prüfung für einen Pull Request.
4. Reiche einen Pull Request ein. Geprüft werden Manifest, Größe und Rechte. Apps mit `LORA_TX`, `SECRETS` oder `BACKGROUND` brauchen ein menschliches Review.
5. Signiert wird erst nach dem Merge, mit dem Katalogschlüssel. Heute geschieht das noch von Hand auf dem Rechner des Projekts; die Signatur im CI und die Veröffentlichung als Release sind bewusst zurückgestellt (siehe [Roadmap-und-Status](Roadmap-und-Status)).

Alles zum Paketformat, zur Signatur und zum Katalog steht unter [Store-und-Spores](Store-und-Spores); der Ablauf für neue Versionen unter [Versionierung-und-Releases](Versionierung-und-Releases).
