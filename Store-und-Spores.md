# Store und Spores

Der Store „Spores“ ist ein statischer, signierter Katalog mit Verweisen auf signierte App-Pakete; diese Seite beschreibt Katalog, Paketformat `.spore`, Signatur, Installation, Updates, Entwicklermodus und den Weg einer App in den Katalog.

![Store im Simulator](images/07-store.png)

## Überblick

| Teil | Wo | Aufgabe |
| --- | --- | --- |
| Katalog `index.json` + `index.json.sig` | Repo [spores](https://github.com/mosscode-os/spores), auf dem Gerät `/sd/store/` | Liste aller Apps mit Prüfsumme und Signatur |
| Pakete `<id>-<version>.spore` | neben dem Katalog | die Apps selbst |
| Store-App `os.mosscode.store` | eingebaute C-App | zeigt den Katalog, installiert, aktualisiert, entfernt (Recht `INSTALL`) |
| Paketdienst `mc_pkg` | OS (L5) | prüft und meldet installierte Apps an |
| Werkzeug `spore` | OS-Repo, `tools/spore` | packt, signiert, prüft, baut den Katalog |

Der Store braucht keinen eigenen Server. Einen **Download** von Katalog und Paketen gibt es bis Mosscode 0.37 nicht (er braucht WLAN); dort kommt der Katalog über die SD-Karte: den Inhalt von `dist/` des Repos `spores` nach `store/` auf die Karte kopieren.

Ab Mosscode 0.38 gibt es einen Download über WLAN: „Katalog aus dem Netz laden“ lädt `index.json` und `index.json.sig` von der Katalog-Adresse (Standard `https://github.com/mosscode-os/spores/releases/latest/download`; im Simulator `--store-url`) auf die SD-Karte. Nur ein korrekt signierter und nicht älterer Katalog ersetzt den auf der Karte. Beim Installieren lädt der Store ein fehlendes Paket selbst herunter; Hash und Signatur werden wie bisher geprüft. Gate `mc_gate_store_refresh`, WebAssembly `mc_store_refresh` (Recht `INSTALL`, ab Gate-ABI 0.23); siehe [Netz-und-Updates](Netz-und-Updates). Der Katalog erscheint als Release im Repo [spores](https://github.com/mosscode-os/spores/releases); ohne Netz bleibt der Weg über die SD-Karte.

## Paketformat `.spore`

Ein Paket `<id>-<version>.spore` ist ein **ZIP ohne Kompression** (Einträge „stored“) mit:

| Eintrag | Inhalt |
| --- | --- |
| `app.json` | Manifest (siehe [App-Entwicklung](App-Entwicklung)) |
| `app.wasm` (oder `entry` aus dem Manifest) | das WebAssembly-Modul |
| `assets/<name>` | optional: Dateien der App (siehe [Canvas-und-Assets](Canvas-und-Assets)), z. B. `strings.txt` für Übersetzungen |

**Sprachpakete** sind Pakete mit `"type": "lang"` in `app.json` (dazu `lang`, `lang_name`), ohne Modul und ohne Rechte; mit Modul oder Rechten lehnt das OS sie ab. Sie liegen wie Apps unter `/sd/apps/<id>/` (Signatur, Update mit `.prev`, Wiederherstellung wie bei Apps), erscheinen aber nicht als Apps. Inhalt und Bau: [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen).

**Tastaturpakete** sind Pakete mit `"type": "keyboard"` (dazu `layout`, `layout_name`), ebenfalls ohne Modul und ohne Rechte, mit `assets/layout.txt` und optionalen Schriften. Sie liegen unter `/sd/apps/<id>/` und erscheinen nicht als Apps. Inhalt und Bau: [Tastaturen](Tastaturen).

Der Leser im OS ist streng: kein Kommentar, kein ZIP64, keine Verschlüsselung, keine doppelten oder überlappenden Einträge, Namen aus `[A-Za-z0-9._-]` in höchstens zwei Ebenen, höchstens 16 Einträge, CRC32 wird geprüft. Ein Paket darf höchstens 4 MiB groß sein. Weil das Modul unkomprimiert am Stück im ZIP liegt, lässt sich die Signatur bei jedem Boot erneut prüfen. Deflate könnte später dazukommen.

## Signatur (Ed25519)

Alles Signierte ist **Ed25519 über den SHA-256-Hash der ganzen Datei**, als Hex-Text gespeichert (128 Zeichen). Verwendet wird Monocypher.

| Was | Signatur |
| --- | --- |
| Paket | `app.sig` neben `app.spore` auf der Karte; im Katalog das Feld `sig` |
| Katalog | `index.json.sig` neben `index.json` |

Das Gerät vertraut öffentlichen Schlüsseln, die in [`main/mc_catalog_keys.h`](https://github.com/mosscode-os/mosscode/blob/main/main/mc_catalog_keys.h) fest eingebaut sind (derzeit der offizielle Katalogschlüssel; höchstens 4 sind möglich). Der **geheime** Schlüssel liegt nie in einem Repo. Eigene Schlüssel erzeugst du mit `spore keygen`.

Maßgeblich sind immer die Rechte aus dem signierten `app.json` im Paket, nicht die Angaben im Katalog.

**Eigene Kataloge:** Ein selbst signierter Katalog funktioniert im Simulator (`--catalog-key`) oder in einer selbst gebauten Firmware mit deinem öffentlichen Schlüssel in `mc_catalog_keys.h`. Weitere Kataloge in den Einstellungen hinzufügen (mit Warnhinweis) sieht der Plan vor; das ist noch nicht umgesetzt. Den offiziellen Katalog signiert das Projekt.

## Katalog `index.json`

```json
{
  "catalog": "mosscode",
  "timestamp": 1796026471,
  "apps": [
    {"id": "org.mosscode.counter", "name": "Zähler", "version": "1.0.0", "os_min": "0.1",
     "caps": ["NOTIFY"], "size_kib": 3, "category": "Werkzeuge",
     "description": "Zählt mit zwei Tasten und merkt sich den Stand. Meldet jeden Zehner.",
     "url": "https://github.com/mosscode-os/spores/releases/latest/download/org.mosscode.counter-1.0.0.spore",
     "sha256": "…", "sig": "…"}
  ]
}
```

| Feld | Bedeutung |
| --- | --- |
| `catalog` | Name des Katalogs |
| `timestamp` | Sekunden seit 1970; muss mit jeder Veröffentlichung wachsen |
| `apps[].id`, `name`, `version`, `os_min`, `caps`, `category`, `description` | wie im Manifest |
| `apps[].type`, `apps[].lang` | nur bei Sprachpaketen: `"type": "lang"` und der Sprachcode; ohne `type` ist der Eintrag eine App |
| `apps[].type`, `apps[].layout` | bei Tastaturpaketen: `"type": "keyboard"` und der Layout-Code |
| `apps[].i18n` | optional: Name und Beschreibung in anderen Sprachen, `spore index` kopiert das Feld aus `app.json` (ab Gate-ABI 0.14) |
| `apps[].size_kib` | Größe des Pakets |
| `apps[].url` | Quelle des Pakets; der **letzte Teil** der URL nennt die Datei in `/sd/store/` (bis es einen Download gibt) |
| `apps[].sha256`, `sig` | SHA-256 und Ed25519-Signatur des Pakets (Hex) |

Der Katalog trägt einen Zeitstempel: Das Gerät lehnt einen Katalog ab, der **älter** ist als der zuletzt geladene. So kann niemand alte, fehlerhafte Versionen zurückspielen. Ein Katalog mit zu hoher `os_min` wird für eine App als „Braucht eine neuere Mosscode-Version“ markiert. Einträge mit Fehlern werden übersprungen.

## Der Store auf dem Gerät

Die Store-App blättert seitenweise statt zu scrollen, damit jeder Seitenwechsel ein einzelner Refresh ist.

| Seite | Inhalt |
| --- | --- |
| Start | Name und Datum des Katalogs, Zahl der Apps; ab Mosscode 0.38 „Katalog aus dem Netz laden“ (siehe unten); Suche (alle Wörter müssen in Name, Beschreibung oder ID vorkommen, Groß- und Kleinschreibung egal) und Kategorie-Chips; Liste mit Zustand je App (neu, installiert, Update); „Meine Apps“, „Katalog neu laden“ |
| Details | Name, Version, Größe, Kategorie, Beschreibung, Rechte, Button „Installieren“ bzw. „Aktualisieren“ bzw. „Entfernen“; nach einem Update zusätzlich „Vorherige Version wiederherstellen“ (ab Mosscode 0.37 „Version X wiederherstellen“) |

![Suche „funk“ mit Kategorie-Chips](images/85-store-suche.png)
| Rechte-Dialog | jedes Recht als Satz; kritische zuerst; „Erlauben und installieren“ oder „Abbrechen“ |
| Meine Apps | alle installierten Apps, auch die nicht im Katalog, mit Entfernen |
| Sprachen | Sprachpakete in einem eigenen Abschnitt; Installieren ohne Rechte-Dialog |
| Tastaturen | Tastaturpakete in einem eigenen Abschnitt; Installieren ohne Rechte-Dialog |

Namen und Beschreibungen folgen der eingestellten Sprache (Feld `i18n`), ohne dass der Katalog neu gelesen wird.

![Store-Details](images/08-store-details.png)
![Rechte-Dialog](images/09-store-rechte.png)

**Rechte als Sätze.** Zum Beispiel: `LORA_TX` = „Darf über Funk senden (Mesh)“, `SD` = „Darf eigene Dateien auf der SD-Karte speichern“, `NOTIFY` = „Darf Mitteilungen anzeigen“, `NFC` = „Darf NFC-Karten lesen, beschreiben und nachahmen“. Kritische Rechte (`LORA_TX`, `SECRETS`, `BACKGROUND`, `SYSTEM`, `INSTALL`) stehen oben.

Offen: mehrere Versionen je App (der Plan nennt die letzten drei).

## Installieren

1. Katalog lesen und die Signatur von `index.json` prüfen (`MC_ERR_DENIED`, wenn unsigniert, von unbekanntem Schlüssel oder älter als der letzte).
2. Rechte anzeigen und bestätigen lassen. Bei einem Update erscheinen **neue** Rechte („Die neue Version möchte zusätzlich: …“).
3. Das Paket aus `/sd/store/` (ab Mosscode 0.38 bei Bedarf zuerst aus dem Netz geladen) nach `/sd/apps/<id>/` kopieren, dabei SHA-256 und Signatur prüfen.
4. `app.json` im Paket mit dem Katalogeintrag vergleichen: Weichen `id`, `version` oder `caps` ab, bricht die Installation ab.
5. Paket als `app.spore` und die Signatur als `app.sig` ablegen; die App meldet sich bei WASM-Host und Shell an und erscheint auf dem Startbildschirm.

Beim Booten prüft `mc_pkg` jede App erneut (Signatur, Paket, Manifest); beim Start liest es das Modul neu und vergleicht es mit dem geprüften Hash. Apps mit zu neuem `os_min` erscheinen als „braucht Update“ und starten nicht. IDs, die mit `os.` beginnen, gehören dem System.

![Zähler installiert](images/10-store-installiert.png)

## Updates

Ein Update nimmt denselben Weg. Die Version muss **höher** sein als die installierte. Die alte Version bleibt unter `/sd/apps/<id>/.prev/`. Eine App, die gerade läuft, lässt sich nicht aktualisieren („Die App läuft gerade. Bitte erst beenden.“). Ab Mosscode 0.38 beendet der Store eine nur pausierte App selbst, bevor er sie aktualisiert, zurücksetzt oder entfernt. Mit „Vorherige Version wiederherstellen“ (ab Mosscode 0.37 „Version X wiederherstellen“ mit der Version der aufbewahrten Fassung, Feld `prev_version` im Store-Eintrag) in den Details (Recht `INSTALL`; Gate `mc_gate_store_rollback`, ab Gate-ABI 0.21, nur für C-Apps; ab Gate-ABI 0.22 auch als WebAssembly-Import `mc_store_rollback`) holt die Store-App die Sicherung zurück: `.prev` läuft wie ein Update durch den Austausch, die bisherige Version wird zur vorherigen, und die Signatur wird beim Aktivieren erneut geprüft. Das lässt sich also wieder rückgängig machen. Auch das geht nur, solange die App nicht läuft.

Während des Austauschs markiert der Paketdienst das laufende Update. Wird es unterbrochen, stellt er beim nächsten Einlesen die gesicherte Version wieder her. Kann der Zeitstempel eines neuen Katalogs nicht dauerhaft gespeichert werden, wird der Katalog nicht angenommen.

## Entfernen

Entfernen löscht App, Dateien unter `/sd/data/<id>/` und ihre Einstellungen. Mit dem Schalter „Daten behalten“ bleiben sie für eine spätere Neuinstallation. Die eingebaute MeshCore-App ist ebenfalls entfernbar („Eingebaut“), siehe [Apps](Apps). Unter „Eingebaut“ steht auch Meshtastic: Es ist ab Werk nicht installiert, und sein Installieren entfernt MeshCore (und umgekehrt); die Daten bleiben, und läuft die andere App noch, verweigert der Store mit „Die App läuft gerade“, siehe [Meshtastic](Meshtastic).

![MeshCore entfernen](images/39-meshcore-entfernen.png)

## Entwicklermodus

Einstellungen → „Entwicklermodus“ lädt auch Apps **ohne gültige Signatur** von der SD-Karte: unsignierte Pakete und entpackte Apps (`app.json` + Modul im Ordner `/sd/apps/<id>/`). Schalten lädt die Apps auf der Karte neu. Nur für eigene Apps einschalten. Siehe [App-Entwicklung](App-Entwicklung).

## Das Werkzeug `spore`

`spore` entsteht beim Host-Build des OS und nutzt denselben Formatcode wie das Gerät: Ein Paket, das es akzeptiert, akzeptiert auch das Gerät.

| Befehl | Wirkung |
| --- | --- |
| `spore keygen KEY` | neues Schlüsselpaar: `KEY` (geheimer Seed, Hex) und `KEY.pub` |
| `spore pack APPDIR [-o OUT]` | `app.json`, Modul und `assets/` zu `<id>-<version>.spore` |
| `spore sign KEY DATEI` | `DATEI.sig`: Ed25519 über SHA-256 der Datei, Hex |
| `spore verify PUB DATEI [SIG]` | prüft die Signatur (Exit-Code 0 = gültig) |
| `spore index --name N --key KEY --url-base URL --out DIR [--timestamp T] PAKETE...` | signierter Katalog `index.json` + `index.json.sig` |
| `spore info PAKET` | zeigt das Manifest eines Pakets |
| `spore os KEY IMAGE VERSION [DIR]` | ab Mosscode 0.38: `os.json` und `os.json.sig` für ein OS-Update (prüft, dass `IMAGE` ein ESP32-App-Image ist), siehe [Netz-und-Updates](Netz-und-Updates) |

Der Simulator vertraut einem eigenen Schlüssel mit `--catalog-key KEY.pub` (siehe [Simulator](Simulator)).

## Wie eine App in den Katalog kommt

![Einreichung: 7 Schritte, 1 Prüfung](images/einreichung.svg)

*Die Grafik zeigt den geplanten Ablauf mit Signatur im CI.*

Der Katalog verweist nur auf **Quellcode**, nicht auf Binärdateien. Gebaut, gepackt und signiert wird aus genau dieser Quelle, damit jedes Paket zum Code passt, aus dem es entstanden ist.

`apps/<id>/spore.json` im Repo `spores`:

```json
{
  "source": "https://github.com/mosscode-os/counter.git",
  "commit": "<voller Commit-Hash>",
  "path": "."
}
```

`sdk.txt` nennt die SDK-Version, mit der gebaut wird (derzeit `v0.15.0`). `tools/build.sh` klont das SDK in dieser Version, holt jede App im festen Commit, baut sie mit `pack-app.sh`, prüft, dass die `id` im Paket dem Ordnernamen entspricht, und schreibt den signierten Katalog:

```sh
tools/build.sh --check          # nur bauen und prüfen (für Pull Requests)
tools/build.sh dist/            # bauen und signieren -> dist/index.json, index.json.sig, *.spore
```

Der Build braucht `git`, `python3`, `clang` mit `wasm32` und `spore` aus dem OS-Repo (Standardort `../mosscode/build-host/spore`, sonst `SPORE`). Der Schlüssel kommt aus der Umgebungsvariablen `MC_CATALOG_KEY`; ohne `--check` bricht der Build ohne ihn ab. Die URL-Basis ist `MC_CATALOG_URL` (Standard: `https://github.com/mosscode-os/spores/releases/latest/download`).

**Einreichen:** Pull Request mit einem neuen Ordner `apps/<id>/spore.json`. Geprüft werden Manifest, Größe und Rechte; Apps mit `LORA_TX`, `SECRETS` oder `BACKGROUND` brauchen ein menschliches Review. Signiert wird erst nach dem Merge.

**Stand:** Signieren im CI und die Veröffentlichung als Release sind bewusst zurückgestellt, bis andere Apps installieren sollen oder das Gerät selbst lädt. Bis dahin kopiert man `spores/dist/` von Hand auf die SD-Karte. Das Repo `spores` hat keine eigene Versionsnummer; der Zeitstempel im Katalog zählt. Mehr zu Versionen: [Versionierung-und-Releases](Versionierung-und-Releases).
