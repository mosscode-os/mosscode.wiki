# 40C3-Namebadge

„40C3_Namebadge“ ist ein Namensschild für den 40C3 „Model Citizens“ (27. bis 30.12.2026): ein Citizen aus dem Citizen Creator des Kongresses, darunter „HELLO / my name is“ und der Name, über den ganzen Bildschirm im Hochformat. Die App ist eine Store-App und zeigt Canvas und Dateien im Paket.

![Das Namensschild im Simulator](images/49-namensschild.png)

| | |
| --- | --- |
| Repo | [40c3-namebadge](https://github.com/mosscode-os/40c3-namebadge) |
| ID | `org.mosscode.namebadge` |
| Version | 1.2.0 |
| Gate-ABI | ab 0.14 (`os_min` `"0.14"`) |
| Rechte | `CANVAS` |
| Größe | 293 KiB (Paket), `psram_kib` 160 |
| Stand | im Simulator geprüft; auf dem echten Panel **ungeprüft** |

## Bedienung

1. **Erster Start:** Die App fragt nach dem Namen („Dein Name“, Eingabefeld „Vorname oder Nick“, Button „Weiter“). Die OS-Tastatur erscheint; der Name steht später groß unten auf dem Schild. Der Name darf bis 63 Byte UTF-8 lang sein (Leerzeichen am Rand werden entfernt).
2. **Citizen zusammenstellen:** Danach öffnet der Editor.
3. **Schild:** Ist der Name gesetzt, zeigt die App beim nächsten Start gleich das Schild.

![Name eingeben](images/46-namensschild-name.png)

### Editor

Der Editor zeigt den Avatar und fünf Zeilen, eine je Teil: **KOPF**, **AUGEN**, **NASE**, **MUND**, **KÖRPER**, mit der Nummer des Teils (z. B. „KOPF 4/10“).

- Ein Tipp auf eine Zeile ändert das Teil: **linke Hälfte zurück, rechte Hälfte vor**.
- Nach dem letzten Teil kommt **„nichts“**: Dann fehlt dieses Teil, zum Beispiel ein Citizen ohne Nase oder nur ein Kopf ohne Körper. Jedes der fünf Teile lässt sich so weglassen.
- **NAME** ändert den Namen, **FERTIG** zeigt das Schild.
- Die Auswahl und der Name bleiben gespeichert (Schlüssel-Wert-Speicher der App).

![Editor](images/47-namensschild-editor.png)
![Editor: Nase „nichts“](images/48-namensschild-teile.png)

### Auf dem Schild

- Ein **Tipp** öffnet die Bearbeitung.
- **Langes Drücken** führt zum Startbildschirm; das gilt für jedes Canvas.
- Im **Ruhezustand** bleibt das Schild stehen: Der Ruhebildschirm erscheint nicht, das E-Paper hält das Bild ohne Strom (siehe [Energie](Energie)).
- **Ausschalten mit Schild** (ab OS 0.29.0): Eine der Tasten 2 Sekunden halten, während das Schild zu sehen ist. Das Gerät geht aus, das Schild bleibt auf dem E-Paper – tagelang ohne Akku. Die Ein-Taste startet das Gerät wieder.

![Das Schild im Ruhezustand](images/50-namensschild-ruhezustand.png)

## Teile

| Teil | Anzahl | Hinweis |
| --- | --- | --- |
| Körper | 7 | |
| Köpfe | 10 | |
| Münder | 10 | |
| Nasen | 6 | |
| Augen | 12 | |
| Logo | 1 | das 40C3-Logo |

Zusammen 45 Teile plus Logo. Jedes Teil gibt es zusätzlich als „nichts“. Die Positionen der Teile auf der 1000 × 1000-Fläche folgen dem inoffiziellen [Citizen Creator von sebastian-tschen](https://github.com/sebastian-tschen/40c3-citizen-creator) (CC0), damit die Citizens gleich aussehen.

Farben: Der dunkle Grund des Styleguides (`#031202`) wird Schwarz, die Hauptfarbe (`#75B54B`) Hellgrau und das helle `#DFEED5` Weiß. Das Schild nutzt damit die vier Stufen des Panels (siehe [Display-und-E-Paper](Display-und-E-Paper)).

## Wie die App arbeitet

Die App zeigt zwei Dinge aus Gate-ABI 0.12, beschrieben unter [Canvas-und-Assets](Canvas-und-Assets):

- **Eigenes Bild:** `mc_canvas_*` (Recht `CANVAS`). Den Avatar setzt die App in Streifen von 20 Zeilen zusammen, weil sie nur 64 KiB hat.
- **Dateien im Paket:** `mc_asset_read` (ohne Recht) liest `citizen.bin` und `fonts.bin` in kleinen Stücken.
- Ein Tipp auf das Canvas kommt als `MC_UI_EV_TAP`; für den Namen schaltet die App auf ihre Widget-Seite um.

## Assets erzeugen

Teile und Schriften sind **vorab gerastert**, weil in 64 KiB weder ein SVG- noch ein TrueType-Renderer Platz hat und die Daten nicht in den linearen Speicher passen. `assets/` liegt fertig im Repo und wird mit `tools/gen_assets.py` aus dem Designpaket des 40C3 erzeugt. Dazu brauchst du Python 3 mit Pillow und `rsvg-convert` (librsvg):

```sh
curl -LO https://events.ccc.de/congress/2026/infos/styleguide/40c3-styleguide-full-latest.zip
unzip -d 40c3 40c3-styleguide-full-latest.zip
tools/gen_assets.py 40c3
tools/preview.py vorschau.png --name "Mossi" --all alle-teile.png
```

`tools/preview.py` zeichnet das Schild wie die App (als PNG in den vier Stufen), prüft die Formate und hilft beim Layout ohne Gerät; `--all` schreibt zusätzlich alle Teile in eine Datei, `--parts B,H,M,N,E` wählt die Teile (ein Index hinter dem letzten Teil lässt es weg).

| Datei | Inhalt |
| --- | --- |
| `citizen.bin` | Kennung `CZN1`, Tabelle mit Teilen (Platz, Nummer, Position, Größe, Bezeichnung) und die lauflängenkodierten Bilddaten in 4 Stufen, jedes Teil schon an seiner Stelle im 360 × 390 Pixel großen Avatar-Feld |
| `fonts.bin` | Kennung `FNT1`, Tabelle der Schriften und Zeichen (Code, Größe, Versatz, Vorschub) und die 1-Bit-Bitmaps: Jersey 10 in 150, 120, 96, 76, 60, 48 und 40 px, Hack Bold 30 px, Hack Regular 20 px |
| `NOTICE.txt`, `LICENSE-Jersey10.txt`, `LICENSE-Hack.txt` | Hinweise und Lizenztexte; sie stecken im Paket |

## Bauen

Mit dem SDK und dem Werkzeug `spore` (siehe [App-Entwicklung](App-Entwicklung)):

```sh
./build.sh            # -> build/org.mosscode.namebadge-1.2.0.spore
```

Zum Ausprobieren im Simulator legst du die App entpackt nach `sd/apps/org.mosscode.namebadge/` (`app.json`, `app.wasm`, `assets/`) und schaltest den Entwicklermodus ein. Der Demo-Katalog des Simulators enthält das Namensschild; die Demo installiert es, gibt den Namen ein, ändert Teile (die Nase bis „nichts“), zeigt das Schild, den Ruhezustand mit Schild und verlässt es per langem Drücken (Bilder 46 bis 50).

## Lizenzen

| Teil | Lizenz |
| --- | --- |
| Code der App | MIT |
| Teile und Logo | 40C3-Designteam, CC0 1.0 |
| Positionen der Teile | nach dem Citizen Creator von sebastian-tschen, CC0 |
| Jersey 10 | SIL Open Font License 1.1 |
| Hack | MIT bzw. Bitstream Vera License |

Mehr dazu: [Lizenzen](Lizenzen).

## Offen

Auf dem echten Panel prüfen (Hardware ab 16.12.2026): Graustufen, der Teil-Refresh im Editor (Grau als Punktraster bis zum nächsten Voll-Refresh) und das Schild im Ruhezustand.
