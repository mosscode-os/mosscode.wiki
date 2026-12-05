# Simulator

`mc_sim` startet den vollständigen Boot des OS am PC mit einem SDL2-Fenster als E-Paper und der Maus als Touch; diese Seite beschreibt Optionen, Tasten, die Demo, Bilder und den simulierten Funk.

![Der Simulator zeigt den Startbildschirm](images/01-startbildschirm.png)

## Was der Simulator ist

- Ein SDL2-Fenster mit 480 × 800 Pixeln in 4 Graustufen ersetzt das Panel. Die Oberfläche zeichnet LVGL wie auf dem Gerät.
- Die Maus tippt. Der Pfeil „‹ App“ oben links führt zurück zum Start, die Glocke markiert Mitteilungen als gelesen.
- Das **Frontlicht** erscheint als warmer Schimmer.
- Der Refresh-Planer arbeitet wie auf dem Gerät: Teil-Refreshs sind nur Schwarz/Weiß (`partial_gray = false`), Grau wird zum Punktraster. Die Refresh-Dauer wird nachgestellt (Standard 400 ms Teil, 2000 ms Voll), damit man die Oberfläche beurteilen kann.
- Ein **farbiger Rahmen** zeigt den gewählten Refresh: **grün** = schneller Teil-Refresh, **blau** = Teil-Refresh mit Graustufen, **rot** = Voll-Refresh (mit Flackern). Diese Rahmen gibt es nur im Simulator.
- Der Akku ist fest auf 3920 mV eingestellt (etwa 64 %, nicht am Laden). Es gibt keinen Summer: Das Log sagt, wann er klingeln würde.
- Der Ruhezustand wartet auf einen Klick oder eine Taste.

Der Simulator ist **kein** Test der Hardware: Treiber, Zeiten und das Aussehen auf dem echten Panel prüft erst der Bring-up ([Hardware-PaperMono](Hardware-PaperMono)).

## Bauen und starten

Der Simulator entsteht beim Host-Build (siehe [Erste-Schritte](Erste-Schritte)). Er braucht SDL2 (`pacman -S sdl2-compat` bzw. `apt install libsdl2-dev`); ohne SDL2 baust du mit `-DMC_BUILD_SIM=OFF`.

```sh
cmake -S host -B build-host
cmake --build build-host
./build-host/mc_sim
```

## Tasten

| Taste | Wirkung |
| --- | --- |
| Maus | tippt auf den Bildschirm |
| `1` | öffnet die Uhr |
| `f` | löst einen Voll-Refresh aus |
| `r` | schaltet die farbigen Refresh-Rahmen an oder aus |
| `c` | nimmt die simulierte SD-Karte heraus bzw. steckt sie wieder ein (ab Mosscode 0.37), siehe [Dateien-und-SD-Karte](Dateien-und-SD-Karte) |
| `s` | schickt das Gerät in den Ruhezustand; ein Klick oder jede Taste weckt es (der weckende Klick löst sonst nichts aus) |
| `k` | eine Taste des Geräts: kurz drücken = Ruhezustand, 2 s halten = Ausschalten (der Simulator bleibt an wie am USB; ein gezeigtes Canvas wie das Namensschild bleibt stehen) |
| `n` | legt die nächste simulierte NFC-Karte auf (zuletzt keine), siehe [NFC](NFC) |
| `p` | ein simuliertes Telefon liest die gerade nachgeahmte NFC-Karte |
| `q` oder `Esc` | beendet den Simulator |

## Optionen

| Option | Wirkung |
| --- | --- |
| `--scale P` | Fenstergröße in Prozent von 480 × 800 (Standard 100); skaliert wird geglättet |
| `--real-size` | zeigt das Panel in der echten Größe (3,97", etwa 235 ppi) |
| `--monitor-ppi N` | Pixeldichte des Monitors für `--real-size`, falls SDL sie falsch meldet (Standard: SDL fragen, sonst 96) |
| `--demo` | spielt einen vorgegebenen Ablauf mit simulierten Tipps ab |
| `--tour` | öffnet Start und alle eingebauten Apps nacheinander und speichert je ein Bild (mit `--shots`) |
| `--lang CODE` | wechselt nach dem Start in diese Sprache (ein Sprachpaket muss auf der Karte liegen) |
| `--headless` | kein Fenster (nur mit `--demo` oder `--tour`) |
| `--shots DIR` | speichert beim Demo-Ablauf nummerierte Bilder (`shot01.bmp`, …) |
| `--screenshot DATEI.bmp` | speichert das Panel am Ende |
| `--clean` | Bilder ohne die farbigen Refresh-Rahmen |
| `--epd-ms P,F` | Dauer von Teil- und Voll-Refresh in ms (Standard 400,2000; mit `--demo` 0,0) |
| `--sd DIR` | benutzt den Ordner `DIR` als microSD-Karte (`/sd`) |
| `--flash DIR` | benutzt den Ordner `DIR` als Flash-Volume (`/flash`) |
| `--store-url URL` | ab Mosscode 0.38: Katalog-Adresse für „Katalog aus dem Netz laden“ (auch `file://`), siehe [Netz-und-Updates](Netz-und-Updates) |
| `--ota-url URL` | ab Mosscode 0.38: Adresse von `os.json` für „Nach Updates suchen“; das Image wird nur geprüft, ein Neustart in ein anderes OS geht nicht |
| `--catalog-key DATEI` | vertraut dem Katalogschlüssel in `DATEI` (64 Hex-Ziffern, wie `spore keygen` ihn schreibt) |

Beispiele:

```sh
./build-host/mc_sim --real-size                      # echte Größe
./build-host/mc_sim --real-size --monitor-ppi 90     # falls SDL den Monitor falsch erkennt
./build-host/mc_sim --epd-ms 400,2000                # Refresh-Zeiten wie auf dem Gerät
./build-host/mc_sim --sd build-host/demo-sd --catalog-key build-host/demo-catalog.key.pub
```

Das Panel hat etwa 235 ppi, ein üblicher Monitor 90 bis 110: In 1:1 wirkt das Bild deshalb gut doppelt so groß und gröber als auf dem Gerät.

## Demo

```sh
./build-host/mc_sim --demo --sd build-host/demo-sd --catalog-key build-host/demo-catalog.key.pub
./build-host/mc_sim --demo --headless --sd build-host/demo-sd --catalog-key build-host/demo-catalog.key.pub --shots bilder/
```

Die Demo tippt Ziffern und Zeichen auch über die Symbolebene der Tastatur (etwa den Hashtag-Kanal `#moos-test` und den Bereich `de-he` in der MeshCore-App) und prüft die Längenhinweise. Sie bedient alle Apps mit simulierten Tipps: Uhr, Hallo, Notizen mit Tastatur, den Leser (EPUB mit Menü und Inhalt, Textdatei), den Store (installiert Zähler, Funkbuch und Namensschild aus dem Demo-Katalog), die MeshCore-App mit allen Werkzeugen, die NFC-App (Lesen, QR-Code, Speicher, Schreiben, Nachahmen; Bilder 72 bis 80, siehe [NFC](NFC)), die Einstellungen, den Ruhezustand und den Wecker (Editor mit Tagen, Liste, Klingeln mit Schlummern, Startbildschirm „Schlummert bis …“; Bilder 81 bis 84). Sie tippt nach **Beschriftung**: Sie sucht das Element im LVGL-Baum, scrollt es ins Bild und wartet bis zu 2 s auf die Seite. Fehlt ein Element, schlägt die Demo fehl (Rückgabewert 1). Sie wartet nicht feste Zeiten, sondern bis alle Apps auf Ereignisse warten (`mc_shell_apps_idle()`) und das Panel fertig ist. Die Demo wechselt außerdem die Sprache (Englisch, Polnisch aus einem Sprachpaket, zurück auf Deutsch) und im Abschnitt „Keyboards“ ein Tastaturpaket aus dem Store installiert, einschaltet und die Tastaturtaste nutzt, siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) und [Tastaturen](Tastaturen). Außerdem hält sie die Gerätetaste, während das Namensschild zu sehen ist (das Schild bleibt stehen), und führt alle Schritte des Gerätetests aus, auch NFC mit einer simulierten Karte (siehe [Apps](Apps#gerätetest)); sie prüft, dass eine gespiegelte X-Achse erkannt wird.

Die Demo läuft auch als Test (`sim_demo`, siehe [CI-und-Tests](CI-und-Tests)). Die Bilder 01 bis 86 in diesem Wiki stammen aus dem Ablauf der Demo (`--shots`).

### Demo-Karte

Der Host-Build erzeugt in `build-host/demo-sd/` eine simulierte SD-Karte: `store/` mit einem Katalog `mosscode-demo` (signiert mit einem Schlüssel, der nur im Build-Ordner liegt) und den vier Store-Apps aus `test/store/`, dazu `books/` mit dem Beispielbuch `Vom Moos.txt`. Den Katalog bauen `host/demo_store.cmake` und `spore index`. Vor jedem Demo-Lauf im Test werden `apps/`, `data/` und `mesh/` der Karte geleert; der Store bleibt.

## Funk zwischen Prozessen

Mehrere Simulatoren auf einem Rechner funken untereinander:

- Transport: UDP-Multicast `239.77.77.77:47777` auf Loopback (TTL 0, nur dieser Rechner), mit nachgestellter Sendezeit.
- Es hören sich nur Prozesse mit **gleicher Frequenz und gleichem Spreizfaktor**; ein Paket kommt mit RSSI −70 dBm und SNR 9 dB an. Eigene Pakete werden verworfen.
- Mit der Umgebungsvariable **`MC_SIM_RADIO_PORT`** wählst du einen anderen UDP-Port, also eine andere „Luft“: Simulatoren auf verschiedenen Ports hören sich nicht. Das nutzt die CI, um mehrere Läufe parallel zu fahren.

```sh
MC_SIM_RADIO_PORT=47900 ./build-host/mc_sim
```

### Echo-Partner

`mc_mesh_echo [NAME] [SEKUNDEN]` ist ein MeshCore-Knoten **ohne Bildschirm** auf demselben simulierten Funk. Er macht sich alle 5 s bekannt und beantwortet jede Direktnachricht mit „Echo: …“ (und einen Ping mit seinem Akku). Standardname ist „Echo“, er läuft bis zum Stopp.

```sh
./build-host/mc_mesh_echo Echo 300 &      # Partner für 300 Sekunden
./build-host/mc_sim --sd build-host/demo-sd --catalog-key build-host/demo-catalog.key.pub
```

Der Partner erscheint in der MeshCore-App als Kontakt „Echo“ (siehe [MeshCore](MeshCore)). Der `sim_demo`-Test startet ihn automatisch; die Demo aus dem Abschnitt oben braucht ihn für die MeshCore-Schritte.

### Meshtastic-Partner

`mc_mt_echo` ist ein Meshtastic-Knoten **ohne Bildschirm** auf demselben simulierten Funk. Hört er einen neuen Knoten, macht er sich mit Knoteninfo, Position und Akku bekannt und grüßt im Hauptkanal; auf Direktnachrichten antwortet er mit „Echo: <Text>“. Die Demo startet ihn neben dem MeshCore-Echo (`mc_mesh_echo`) und zeigt Meshtastic in den Bildern 61 bis 71 (siehe [Meshtastic](Meshtastic)). Der simulierte Funk trennt Pakete jetzt auch nach Bandbreite und Sync-Word.

## WLAN im Simulator

Ab Mosscode 0.38 gibt es drei simulierte Netze: „Moos-WLAN“ (Passwort `moosmoos`), „Funkhaus“ (Passwort `kurzwelle`) und „Café Flechte“ (offen). Downloads macht der Simulator mit libcurl (`https`, `http`, `file`). Siehe [Netz-und-Updates](Netz-und-Updates).

## Eine App im Simulator testen

Entpackte Apps liest der Simulator im Entwicklermodus von der simulierten Karte; die Schritte stehen unter [App-Entwicklung](App-Entwicklung). Kürzer geht es seit SDK 0.16 mit `tools/run-app.sh APPDIR`.
