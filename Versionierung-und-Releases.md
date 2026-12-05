# Versionierung und Releases

Mosscode nutzt Semantic Versioning in der Beta (`0.MINOR.PATCH`); diese Seite beschreibt, was eine Version auslöst, wie Tags gesetzt werden, wie Apps eigene Versionen führen, wie die MeshCore-App ins OS kommt und wie der Katalog neu entsteht.

## Semver in der Beta

Version `MAJOR.MINOR.PATCH`. Solange ein Projekt noch nicht live ist, gilt striktes `0.MINOR.PATCH`: Die Major-Version bleibt `0`. Der Sprung auf `1.0.0` ist eine bewusste Entscheidung für die erste stabile Version und geschieht nicht automatisch.

| Stufe | Wann | Folge |
| --- | --- | --- |
| **MINOR** (`0.X.0`) | eine neue, für Nutzer oder API-Konsumenten sichtbare Funktion oder ein neues Modul (neue App, neuer Dienst, neues Widget, neue Gate-Funktionen) | PATCH wird auf `0` zurückgesetzt |
| **PATCH** (`0.x.X`) | Bugfixes, Security-Fixes, Refactorings, Chores, Konfigurationsänderungen | mehrere zusammengehörige Fix-Commits (z. B. alle Funde eines Code-Reviews) zählen als **ein** Patch-Release |
| kein Bump | reine Dokumentation oder Tooling ohne Verhaltensänderung | |

Steht die Version an mehreren Stellen, müssen alle denselben Wert haben.

## Welche Versionen es gibt

| Teil | Versionsstand | Wo die Version steht |
| --- | --- | --- |
| OS ([mosscode](https://github.com/mosscode-os/mosscode)) | 0.36.0 | `version.txt` |
| Gate-ABI | 0.20 | `MC_GATE_ABI_MAJOR`/`MC_GATE_ABI_MINOR` in `mc_gate.h`; eine neue Gate-Funktion hebt die Minor-Version der ABI, siehe [Gate-und-Capabilities](Gate-und-Capabilities) |
| SDK ([sdk](https://github.com/mosscode-os/sdk)) | 0.15.0 | `version.txt`, Tags `vX.Y.Z` |
| Store-Apps | je App, z. B. Zähler 1.0.0 | `app.json` im Repo der App, Tags `vX.Y.Z` |
| MeshCore-App (eingebaut) | 0.8.0 | Manifest in `app_meshcore.c`, Tags `vX.Y.Z` |
| NFC-App (eingebaut) | 0.1.0 | Manifest in `app_nfc.c` |
| Katalog ([spores](https://github.com/mosscode-os/spores)) | keine Nummer | der Zeitstempel im Katalog zählt |

Die Version des OS und die Gate-ABI sind getrennt: Das OS zählt Releases, die ABI zählt Erweiterungen der App-Schnittstelle (die meisten OS-Minor-Releases mit neuen Gate-Funktionen heben auch die ABI).

## Ablauf eines Versions-Bumps

1. Die Version an **allen** Stellen auf den neuen Wert setzen (identischer Wert).
2. Einen eigenen Commit dafür erstellen: `chore: bump version to X.Y.Z`.
3. Einen **annotierten** Tag auf genau diesen Commit setzen:

   ```sh
   git tag -a vX.Y.Z -m "<kurze Zusammenfassung der enthaltenen Änderungen>"
   ```

4. Commit und Tag pushen:

   ```sh
   git push && git push --tags
   ```

Nicht jeder einzelne Commit bekommt einen Tag: Tags markieren Feature-Meilensteine (MINOR) oder gebündelte Fix-Releases (PATCH). Das bisherige Muster zeigt `git tag -n99`:

```
v0.20.0  WebAssembly imports for system, alarms, mesh and radio (gate ABI 0.8)
v0.20.1  Stop WebAssembly apps that loop without calling the OS
v0.24.0  Canvas for apps, files of the package (gate ABI 0.12), name badge in the demo
v0.24.1  Valid prefixes for new mesh identities, faster local CI
v0.26.0  GPL-3.0-or-later, windowed partial refresh with RAM 2 kept in step, firmware build fixed
v0.26.1  Review fixes: interrupted file and store updates recovered, mesh and settings storage hardened, DST alarms, WASM start functions refused
v0.27.0  Languages: German and English built in, language packs with fonts, gate ABI 0.14
v0.27.1  Language pack checker, simulator tour and --lang
v0.28.0  Keyboard layouts: built-in German and English, keyboard packs, gate ABI 0.15
v0.29.0  Device test app, keys switch off, a shown canvas stays when switching off, device script
```

Der Push des Tags löst bei aktivem Pre-Push-Hook keine zweite CI aus, siehe [CI-und-Tests](CI-und-Tests).

## Eigene Repos je App

Jede App hat ein eigenes Repo; **die Version der App ist die Version des Repos**:

- Trage die Version in `app.json` ein (bei der MeshCore-App im Manifest in `app_meshcore.c`).
- Setze einen annotierten Tag `vX.Y.Z` auf den Bump-Commit, z. B. `git tag -a v1.1.0 -m "Zähler 1.1.0"`.
- Der Katalog baut aus dem Commit des Versions-Tags. App-Änderungen brauchen kein SDK-Release mehr, und das SDK bleibt frei von App-Releases.

Die Apps dürfen im Katalog nur wachsende Versionen haben: Ein Gerät installiert ein Update nur, wenn die Version **höher** ist als die installierte.

## Neue Version einer Store-App in den Katalog bringen

1. Im Repo der App Version in `app.json` erhöhen, committen, Tag `vX.Y.Z` setzen, pushen.
2. Im Repo [spores](https://github.com/mosscode-os/spores) den `commit` in `apps/<id>/spore.json` auf den **vollen Commit-Hash des Tags** setzen. Der Ordnername ist die `id`.
3. Brauchte die App eine neue SDK-Version, `sdk.txt` anpassen (derzeit `v0.15.0`).
4. `tools/build.sh --check` prüfen lassen, dann den Katalog bauen und signieren (siehe unten). Ein Pull Request ändert nur `spore.json`.

## MeshCore-App im OS aktualisieren

Die MeshCore-App ist ein Git-Submodul des OS-Repos (`apps/app_meshcore`, Repo [meshcore-app](https://github.com/mosscode-os/meshcore-app)). Eine neue App-Version kommt ins OS, indem das Submodul auf den neuen Commit zeigt:

```sh
cd mosscode/apps/app_meshcore
git fetch --tags
git checkout vX.Y.Z
cd ../..
git add apps/app_meshcore
git commit -m "Update the MeshCore app to X.Y.Z"
```

Dann gilt der normale Ablauf für das OS: Die Änderung ist ein PATCH-Release (z. B. 0.24.3 mit MeshCore-App 0.6.1), also Bump, Tag, Push. Gebaut und getestet wird die App im OS-Repo: Host-Build, Simulator-Demo, Firmware und Schichtprüfung (`tools/ci.sh`).

Neue App-Funktionen mit neuen Gate-Funktionen brauchen zuerst das OS mit der neuen ABI (MINOR), dann die App.

## Katalog neu bauen

Der Katalog entsteht aus den Quellen, nicht aus Binärdateien (siehe [Store-und-Spores](Store-und-Spores)):

```sh
cd spores
tools/build.sh --check          # prüfen, ohne zu signieren
tools/build.sh dist/            # bauen und signieren (Schlüssel in MC_CATALOG_KEY)
```

Das schreibt `dist/index.json`, `dist/index.json.sig` und alle `.spore`-Pakete. Der Katalog trägt einen neuen, größeren **Zeitstempel**; ein Gerät lehnt einen älteren Katalog ab. Bis es einen Download und ein Release gibt, kopierst du `dist/` von Hand nach `store/` auf die SD-Karte. Das Signieren im CI nach dem Merge und die Veröffentlichung als Release sind bewusst zurückgestellt, bis andere Apps installieren sollen oder das Gerät selbst lädt.

Der geheime Schlüssel gehört nie in ein Repo; das Gerät vertraut dem öffentlichen Schlüssel in `main/mc_catalog_keys.h`.

## OS-Release für Updates per OTA

Ab Mosscode 0.38 prüft das Gerät OS-Updates aus einem Release des OS-Repos: neben dem Firmware-Image liegen `os.json` und `os.json.sig`, erzeugt mit `spore os KEY IMAGE VERSION [DIR]` und signiert mit dem Katalogschlüssel. Das Release muss unter `https://github.com/mosscode-os/mosscode/releases/latest/download/os.json` erreichbar sein. Ablauf und Format: [Netz-und-Updates](Netz-und-Updates).

## Commit-Konventionen

- Commit-Messages auf Englisch, im Imperativ, erste Zeile kurz (höchstens etwa 72 Zeichen): `Add the page widget`, `Fix the firmware build and let the CI notice a broken one`.
- Der Bump-Commit heißt immer `chore: bump version to X.Y.Z`.
- Dokumentation und Kommentare für Anwender sind deutsch. Siehe [Repos-und-Mitarbeit](Repos-und-Mitarbeit).
