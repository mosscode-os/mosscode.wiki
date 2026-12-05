# Apps

Mosscode kennt zwei Arten von Apps mit demselben Manifest und denselben Capabilities: eingebaute C-Apps in der Firmware und WebAssembly-Apps („Sporen“) von der SD-Karte; diese Seite stellt alle vorhandenen Apps vor.

## Zwei Arten im Vergleich

| | Eingebaute C-App | WebAssembly-App (Store) |
| --- | --- | --- |
| Laufzeit | eigener FreeRTOS-Task | WAMR-Interpreter in eigenem Task |
| Isolation | keine, nur Prüfung am Gate (Audit) | Sandbox: Zugriff nur über die Importe aus `mosscode.h`, jeder Zeiger und jeder Aufruf wird geprüft |
| Installation | im Firmware-Build | `.spore`-Paket auf der SD-Karte, über den Store oder im Entwicklermodus |
| Gate | alle Funktionen | Teilmenge, siehe [Gate-und-Capabilities](Gate-und-Capabilities) |
| Lizenz | Teil der Firmware (GPL), die MeshCore-App steht unter MIT | frei wählbar, siehe [Lizenzen](Lizenzen) |
| Beispiele | Uhr, Einstellungen, MeshCore, Leser | Zähler, Funkbuch, 40C3_Namebadge |

## Eingebaute C-Apps

Alle eingebauten Apps sind zweisprachig (Deutsch, Englisch); die MeshCore-App nutzt dabei die englischen Begriffe der MeshCore-Apps. Ihre Texte stehen in `strings.tsv` (siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen)).

Sie liegen im OS-Repo unter `apps/app_*` (Schicht L6) und nutzen nur das Gate.

| App | ID | Version | Rechte | Zweck |
| --- | --- | --- | --- | --- |
| Uhr | `os.mosscode.clock` | 0.3.0 | `NOTIFY` | Uhrzeit, Datum, Timer, vier Wecker (Tage, einmalig, Schlummern) |
| Hallo | `os.mosscode.hello` | 0.3.0 | `NOTIFY` | Beispiel-App: sendet Mitteilungen, merkt sich die Starts |
| Notizen | `os.mosscode.notes` | 0.2.0 | keine | kurze Liste, Eingabe über die OS-Tastatur, antippen hakt ab |
| Einstellungen | `os.mosscode.settings` | 0.2.0 | `FRONTLIGHT`, `EPD_REFRESH`, `SYSTEM` | Frontlicht, Bildschirm auffrischen, Refresh-Art, Energie, Funk, Tastatur, Sprache, Entwicklermodus, Info |
| Store | `os.mosscode.store` | 0.3.0 | `INSTALL`, `SD`, `NET` | Katalog mit Suche und Kategorien, Rechte-Dialog, Installieren, Aktualisieren, vorherige Version wiederherstellen, Entfernen; Abschnitte „Sprachen“ und „Tastaturen“ |
| MeshCore | `os.mosscode.meshcore` | 0.8.0 | `LORA_RX`, `LORA_TX`, `SD` | Chat über LoRa, siehe [MeshCore](MeshCore) |
| Meshtastic | `os.mosscode.meshtastic` | 0.2.0 | `LORA_RX`, `LORA_TX`, `SD` | Chat über LoRa im Meshtastic-Netz, ab Werk nicht installiert, siehe [Meshtastic](Meshtastic) |
| NFC | `os.mosscode.nfc` | 0.2.0 | `NFC` | Karten und Anhänger lesen und beschreiben, Karte nachahmen, siehe [NFC](NFC) |
| Gerätetest | `os.mosscode.diag` | 0.1.0 | `SYSTEM`, `FRONTLIGHT`, `NOTIFY`, `SD`, `CANVAS`, `BACKGROUND`, `EPD_REFRESH`, `NFC` | prüft Uhr, Akku, SD-Karte, Funk und NFC, dazu Bildschirm, Schlieren, Touch, Frontlicht und Summer; Akku-Protokoll, siehe [Gerätetest](#gerätetest) |
| Leser | `os.mosscode.reader` | 0.1.0 | `SD`, `CANVAS`, `EPD_REFRESH` | EPUB und Textdateien aus `/books`, siehe [Leser](#leser) |

IDs, die mit `os.` beginnen, gehören dem System; Store-Apps dürfen sie nicht nutzen. **MeshCore** ist eine *optionale* eingebaute App: ab Werk installiert, im Store unter „Eingebaut“ entfernbar und wieder installierbar. Ihr Repo ist [meshcore-app](https://github.com/mosscode-os/meshcore-app), eingebunden als Git-Submodul unter `apps/app_meshcore`. Sie bleibt eine C-App, weil die Mesh-Funktionen ab Gate-ABI 0.9 nur für C-Apps da sind. **Meshtastic** ist ebenfalls optional, aber ab Werk **nicht** installiert (Repo [meshtastic-app](https://github.com/mosscode-os/meshtastic-app), Submodul `apps/app_meshtastic`, MIT). Es läuft nur eine der beiden Funk-Apps: Installieren der einen entfernt die andere, deren Daten bleiben; läuft die andere noch, verweigert der Store mit „Die App läuft gerade“.

![Uhr](images/02-uhr.png)
![Notizen](images/06-notizen.png)
![Hallo](images/04-hallo.png)

### Gerätetest

Für den Bring-up und für Strommessungen. Er prüft auf einmal Uhr (RTC), Akku, SD-Karte (schreibt und liest `geraetetest.txt`) und Funk; danach Schritt für Schritt:

- **Bildschirm:** ein Testbild (schwarzes Quadrat oben links, vier graue Balken), dann die Frage, ob es stimmt.
- **Schlieren (Teil-Refresh):** Nach einem Voll-Refresh wechselt ein Schachbrett mit Teil-Refreshs, bis der nächste ohnehin voll wäre (10), dann wird das Feld weiß; die Frage ist, ob Schatten bleiben. Wenn ja: `MC_DISPLAY_PARTIAL_LIMIT` senken oder die Refresh-Art „Ganz“ oder „Nur voll“ wählen (siehe [Display-und-E-Paper](Display-und-E-Paper)). Bei „Nur voll“ entfällt der Test.
- **NFC:** Die App prüft, ob der Chip antwortet, und bittet um eine Karte an der Rückseite; sie zeigt Typ und UID. Kommt keine Karte, bleibt der Punkt offen (das ist kein Fehler des Chips). Siehe [NFC](NFC).
- **Touch:** drei Kreuze (oben links, oben rechts, unten links). Die App erkennt gespiegelte X- oder Y-Achse und vertauschte Achsen und nennt die passenden Touch-Konstanten in `mc_board`.
- **Frontlicht:** erst hell, dann gedimmt, dann die Frage.
- **Summer:** ein Timer von 1 s läutet, dann die Frage.

Am Ende steht eine Zusammenfassung („x von 10 geprüft, y mit Fehler“). Der Schalter „Akku-Protokoll“ schreibt jede Minute Laufzeit, Spannung, Prozent und Laden in `akku.csv` im Datenordner der App (die letzten 240 Zeilen); er läuft im Hintergrund weiter. Mehr: [Hardware-PaperMono](Hardware-PaperMono).

### Leser

Eingebaute C++-App (ab OS 0.31.0; vorher die Store-App `org.mosscode.reader`). Liest EPUB (2 und 3) und UTF-8-Textdateien aus `/books` der SD-Karte. Gesetzt wird mit der Engine [FreeInkBook](https://github.com/MarsTechHAN/freeink-sdk-mono) (MIT, `third_party/freeinkbook`): CSS des Buchs, Zeilenumbruch nach Unicode, Silbentrennung für Deutsch und Englisch (dann Blocksatz, andere Sprachen linksbündig), Bilder, Inhaltsverzeichnis. Schrift ist „Mosscode Book“, eine zugeschnittene IBM Plex Serif.

- Bücherliste mit Lesestand in Prozent; das zuletzt gelesene Buch öffnet wieder.
- Lesen auf der Leinwand im Seitenmodus: rechts tippen blättert vor, links zurück, oben öffnet das Menü (Weiterlesen, Bücherliste, Schriftgröße in vier Stufen, Inhalt). Langer Druck führt zum Startbildschirm.
- Jedes Kapitel wird einmal gesetzt und als Seitencache im Datenordner der App abgelegt; danach ist Blättern nur noch Lesen einer Seite. Die Stelle wird als Kapitel und Zeichen gespeichert und bleibt beim Wechsel der Schriftgröße erhalten; die Caches der alten Größe werden dabei gelöscht, die Caches von der Karte entfernter Bücher beim nächsten Anzeigen der Bücherliste.

![Leser: Bücher](images/12-leser-buecher.png)
![Leser: EPUB-Seite](images/13-leser-epub.png)
![Leser: Menü](images/14-leser-menue.png)

## Store-Apps

Jede Store-App hat ein eigenes Repo mit `app.json`, Quellen und `build.sh`; die App-Version ist die Version des Repos (Tags `vX.Y.Z`).

| App | ID | Version | Repo | `os_min` | Rechte | Größe |
| --- | --- | --- | --- | --- | --- | --- |
| Zähler | `org.mosscode.counter` | 1.1.0 | [counter](https://github.com/mosscode-os/counter) | 0.14 | `NOTIFY` | 3 KiB |
| Funkbuch | `org.mosscode.radiolog` | 1.1.0 | [radiolog](https://github.com/mosscode-os/radiolog) | 0.14 | `LORA_RX`, `LORA_TX` | 4 KiB |
| 40C3_Namebadge | `org.mosscode.namebadge` | 1.2.0 | [40c3-namebadge](https://github.com/mosscode-os/40c3-namebadge) | 0.14 | `CANVAS` | 293 KiB |

Alle vier sind im signierten Katalog des Repos [spores](https://github.com/mosscode-os/spores) (siehe [Store-und-Spores](Store-und-Spores)) und im Demo-Katalog des Simulators. Alle vier haben Texte auf Deutsch und Englisch und folgen dem Sprachwechsel (siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen)). Auf echter Hardware sind sie **ungeprüft**.

Neben den Apps liegen im Katalog Sprachpakete und die Tastaturpakete `org.mosscode.kbd-fr` und `org.mosscode.kbd-pl` (Repos [kbd-fr](https://github.com/mosscode-os/kbd-fr), [kbd-pl](https://github.com/mosscode-os/kbd-pl)); sie erscheinen nicht als Apps, siehe [Tastaturen](Tastaturen).

### Zähler

Die erste Store-App und der kleinste Einstieg in eine WebAssembly-App: Buttons „+1“, „−1“ und „Zurücksetzen“, ein großer Zähler, der Stand bleibt im eigenen Schlüssel-Wert-Speicher, und jeder Zehner kommt als Mitteilung. Zeigt Widgets, Ereignisse, `mc_kv_*` und `mc_notify`.

![Zähler](images/11-zaehler-von-sd.png)

### Funkbuch

Zeigt den Funk (Frequenz, empfangene Pakete, Signal) und die letzten acht Nachrichten aller Chats und Kanäle des Mesh-Knotens auf einer Seite; ein Button „Bekannt machen“ sendet ein Advert. Fragt alle 2 s ab und zeichnet nur bei Änderungen neu, denn jede Änderung kostet einen E-Paper-Refresh. Zeigt die Mesh- und Funk-Importe aus Gate-ABI 0.8.

![Funkbuch im Store](images/34-funkbuch-im-store.png)
![Funkbuch](images/37-funkbuch.png)

### 40C3_Namebadge

Namensschild für den 40C3 „Model Citizens“ mit eigenem Bild über den ganzen Bildschirm und Teilen aus dem Paket. Eigene Seite: [40C3-Namebadge](40C3-Namebadge).

![Namensschild](images/49-namensschild.png)

## Eigene App schreiben

Wie du eine App baust, packst, testest und in den Katalog bringst: [App-Entwicklung](App-Entwicklung).
