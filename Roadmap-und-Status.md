# Roadmap und Status

Diese Seite zeigt die Wellen des Projekts, was fertig ist, was offen ist und welche Probleme bekannt sind.

![Roadmap: 6 Wellen, 5 Gates](images/roadmap.svg)

*Die Grafik zeigt den Plan; der tatsächliche Stand steht in den Tabellen unten.*

## Stand in einem Satz

Das OS (0.36.0) läuft vollständig im Simulator, einschließlich MeshCore, Meshtastic, NFC, Store und WebAssembly-Apps; die Treiber für das Gerät sind geschrieben, aber **noch nie auf echter Hardware gelaufen** (Gerät ab 16.12.2026). Termine setzt das Projekt erst, wenn Welle 1 gemessen ist.

## Wellen

Jede Welle endet an einem **Gate**, das auf echter Hardware geprüft wird (ab Welle 1). Wie bei Lichen OS darf die Liste der Schichtverstöße nur schrumpfen. Der MVP steht nach Welle 2, MeshCore folgt in Welle 3, der Store in Welle 5. Teile der späteren Wellen sind host-only vorgezogen.

| Welle | Inhalt laut Plan | Stand |
| --- | --- | --- |
| **0** Grundlagen (host-only) | Repo, Build mit ESP-IDF, `layers.conf` und Schichtprüfung, Gate-Skelett, Simulator für UI und Refresh am PC | **fertig** |
| **1** Hardware-Bring-up | Board/HAL, M5PM1, IO-Expander, Tasten, Touch, E-Paper mit OTP-Wellenform, Frontlicht, Akku | Treiber geschrieben und gebaut, **ungeprüft**; Checkliste unter [Hardware-PaperMono](Hardware-PaperMono) |
| **2** OS-Dienste und Shell (MVP) | Einstellungen, Dateisystem, Mitteilungen, Uhr, WLAN-Setup, Refresh-Planer, Shell, OTA mit A/B-Slots | zum Teil host-only fertig (Mitteilungen, Shell, App-UI, Uhr, Einstellungen, Energie, Wecker, Dateien auf der SD-Karte, Refresh-Planer); offen: WLAN, NTP, OTA, Flash-Dateisystem |
| **3** MeshCore | Funk-Besitzer im OS, Board-Variante für den SX1262, Chat mit Kontakten, Sicherung der Identität | host-only weit über den Plan hinaus fertig (siehe [MeshCore](MeshCore)); Treiber ungeprüft |
| **4** App-Lebenszyklus | Quoten, Task-Buch, Stoppen mit Frist, Absturz-Zuordnung, abgesicherter Modus, Einstellungsseite „Apps“, NFC-Dienst | vorgezogen und host-only fertig, außer „Pausieren statt Beenden“ (NFC-Dienst seit 0.33.0 im Simulator fertig) |
| **5** WebAssembly und Store | WAMR-Laufzeit, Gate-Funktionen als Importe, Paket-Signaturen, Store-App mit Katalog | fertig ohne Download (Katalog und Pakete über die SD-Karte) |

**Die Gates (Plan):** Schichtprüfung im CI grün (erreicht) · Bild, Touch und Akku-Anzeige laufen 24 h stabil · MVP-Shell mit Startbildschirm und Einstellungen läuft · Nachrichten mit einem anderen MeshCore-Knoten ausgetauscht · Ein App-Absturz löst den abgesicherten Modus aus, und das OS läuft weiter. Alle außer dem ersten verlangen echte Hardware.

## Was fertig ist

| Bereich | Stand |
| --- | --- |
| Kern | Schichten L0 bis L6 ohne Verstöße; Gate mit Capabilities, Quoten, Ops-Tabelle; Speicher-, Task- und Einstellungsdienst; Absturzbuch und abgesicherter Modus |
| Oberfläche | Moospolster-Design, Shell, Statusleiste, Mitteilungen, 20 Widgets, OS-Tastatur (QWERTZ, US-QWERTY, Tastaturpakete), Ruhebildschirm, Ausschalten, Wecker-Hinweis |
| E-Paper | Display-Dienst mit Refresh-Planer, Refresh in eigenem Task, 4 Graustufen, Punktraster, SSD1677-Treiber mit Teil-Refresh im Fenster und RAM 2 |
| Energie | Ruhezustand mit Aufwecken, Akku, „lädt“, Frontlicht, Ausschalten |
| Apps | Uhr, Hallo, Notizen, Einstellungen, Store, MeshCore, Leser, NFC; Zähler, Funkbuch, 40C3_Namebadge |
| WebAssembly | WAMR-Interpreter, Sandbox mit geprüften Zeigern und Rechten, Importe bis Gate-ABI 0.21 (Canvas, Dateien im Paket, Sprachen, NFC, Mesh-Funktionen, Bilder) |
| Store | signierter Katalog (Ed25519), Pakete `.spore`, Installieren, Aktualisieren (Vorgänger in `.prev/`, wiederherstellbar), Suche und Kategorien, Entfernen, Entwicklermodus, Werkzeug `spore` |
| MeshCore | Chats, Kanäle, Kontakte, Repeater/Räume/Sensoren (Anmelden, Status, Telemetrie, Regionen, Konsole), Ping, Trace, Bereich, Positionen, Export und Import |
| Meshtastic | Chats, Kanäle mit QR-Code und Link, Knoten, PKI-Direktnachrichten, Zustände bis „zugestellt“, Weiterleiten, Traceroute; im Simulator fertig, siehe [Meshtastic](Meshtastic) |
| NFC | Karten lesen (Typ, UID, Inhalt, QR-Code, Speicher), beschreiben (Text, Link, Kontakt), NTAG215 nachahmen; im Simulator fertig, siehe [NFC](NFC) |
| Sprachen | Deutsch und Englisch eingebaut, weitere als Sprachpakete aus dem Store, siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) |
| Werkzeuge | Simulator mit Demo, lokale CI mit Sanitizern, Schichtprüfung, Katalog-Build |

## Offene Aufgaben

### Hardware

- **Welle 1 ab Lieferung:** alles aus der [Checkliste](Hardware-PaperMono) auf dem Gerät prüfen; `docs/bringup.md` hat dafür einen Tagesplan ab 16.12.2026.
- Oberfläche auf dem echten Panel prüfen: Hellgrau-Flächen (Symbolkreise, Auswahlleisten) im Teil-Refresh als Raster, Lesbarkeit der 16-px-Schrift.
- Namensschild auf dem Panel: Graustufen, Teil-Refresh im Editor, Schild im Ruhezustand (Kongress 27. bis 30.12.2026).
- Alle Store-Apps auf dem Gerät prüfen.
- LoRa: TCXO, Antennenschalter und DIO2 prüfen; mit echten Repeatern und Räumen testen (Anmelden, Status, Telemetrie, Regionen, Konsole, Raum-Beiträge, Trace).
- Stromaufnahme messen; Weiterlaufen von MeshCore im Ruhezustand und Akku-Strategie entscheiden.

### OS

- WLAN-Setup, NTP, OTA mit A/B-Slots (Welle 2): mit Mosscode 0.38 im Simulator umgesetzt (siehe [Netz-und-Updates](Netz-und-Updates)), auf echter Hardware zu prüfen; Katalog und OS erscheinen als GitHub-Releases (OS-Image ungetestet).
- Uhrzeit auf dem Gerät: Stellen von Hand und die RTC kommen mit Mosscode 0.37 (noch nicht auf echter Hardware geprüft); offen ist NTP.
- Flash-Dateisystem: LittleFS auf `storage` hängt seit 0.36.0 unter `/flash`, ab 0.37 liegen dort die MeshCore-Kontakte; Kandidaten für mehr sind Schriften.
- SD-Karte im Betrieb wechseln (Erkennungs-Pin): mit Mosscode 0.37 umgesetzt, auf echter Hardware zu prüfen.
- Speicherquote für den Datenordner einer App: mit Mosscode 0.37 umgesetzt (`data_kib`, siehe [Dateien-und-SD-Karte](Dateien-und-SD-Karte)).
- „Scharfe Schrift (Test)“ auf dem echten Panel mit dem Punktraster vergleichen (ab Mosscode 0.37).
- Pausieren statt Beenden für Apps ohne `BACKGROUND` (Welle 4): mit Mosscode 0.38 umgesetzt (siehe [Architektur](Architektur)).
- Refresh-Profil `text`: Der Planer wählt bei geglättetem LVGL-Text fast immer den Teil-Refresh mit Graustufen; mit echtem Panel abstimmen (1-Bit-Ausgabe, Dithering). Das Manifest-Feld `refresh` wird noch nicht ausgewertet.
- WebAssembly-Importe für Energie ändern (`power_set_idle`, `power_sleep`), Funk ändern, Entwicklermodus und Store (für Store-Apps bisher nicht nötig).
- Leser: Tempo beim Setzen langer Kapitel auf dem Gerät prüfen.
- Offene Fragen aus dem Plan klären: MeshCore-Capabilities, Speicherschutz über die Permission Control (PMS) des ESP32-S3, Lizenz von Lichen OS.

### Store und SDK

- Download von Katalog und Paketen: ab Mosscode 0.38 im Simulator umgesetzt, der Katalog erscheint als Release in `spores`; mehrere Versionen je App (der Plan nennt die letzten drei).
- Signieren im CI nach dem Merge: bewusst zurückgestellt; der Katalog wird bis dahin von Hand gebaut, signiert und als Release in `spores` veröffentlicht.
- Prüfungen für Pull Requests: Größe, Rechte, Simulator-Lauf; Review-Pflicht für `LORA_TX`, `SECRETS`, `BACKGROUND`.
- SDK: `spore new` (Vorlage), `spore run` (Simulator mit der App), `spore push` (aufs Gerät im Entwicklermodus); ein Simulator für App-Entwickler; Importe für Netz und Rust-Bindings sind ab SDK 0.17 da (siehe [App-Entwicklung](App-Entwicklung)); `tools/new-app.sh`, `run-app.sh` und `push-app.sh` ersetzen `spore new/run/push` seit SDK 0.16.

### MeshCore

Gegenüber der Android-App fehlen QR-Codes scannen und eine Karte als Grafik. 
### Meshtastic

Offen: Test am Gerät mit echten Meshtastic-Knoten und der Meshtastic-App, geplant am 40C3 (Mitlesen im LongFast-Kanal, DM an ein Handy, Kanal-Link per QR-Code, Traceroute über fremde Router). Weitere Regionen als EU_868, Admin-Nachrichten, Store & Forward und `next_hop` fehlen, siehe [Meshtastic](Meshtastic#grenzen-und-offene-punkte).

### NFC

Offen: alles am Gerät prüfen (Chip, Reichweite, Umschaltung zwischen Leser und Emulation, Antwortzeiten der Emulation, Test mit Android und iPhone, Stromaufnahme), Lieferung ab 16.12.2026. Hilfsfunktionen für NDEF fehlen noch für WebAssembly-Apps, siehe [NFC](NFC#grenzen-und-offene-punkte).

## Bekannte Probleme und Risiken

| Problem | Auswirkung | Gegenmaßnahme |
| --- | --- | --- |
| E-Paper-Wellenformen (M5GFX) laut M5Stack für das PaperMono instabil; Dauer-Teilrefresh kann das Panel schädigen | das größte Risiko: Display-Fehler, Ghosting, im schlimmsten Fall defektes Panel | die im Panel gespeicherten OTP-Wellenformen des Herstellers nutzen, zentraler Refresh-Planer, Voll-Refresh nach 10 Teil-Refreshs |
| Gerätetreiber ungetestet | Ausrichtung des E-Papers (`flip_x`/`flip_y`/`gray_flip_y`), Touch-Achsen und aus der flachen PinMap erschlossene IOE-Pins können falsch sein | Bring-up-Checkliste |
| LoRa ungetestet | TCXO, Antennenschalter, DIO2 sind Annahmen | Bring-up Schritt 10 |
| PSRAM-Modus (Octal) und Pins ungeprüft | `SPIRAM_IGNORE_NOTFOUND` ist an | Bring-up Schritt 1 |
| MeshCore-Server-Funktionen nur gegen einen Test-Server geprüft | Abweichungen von echter Repeater- und Raum-Firmware möglich | Test mit echten Geräten |
| Meshtastic nur gegen einen nachgebauten Knoten geprüft | Abweichungen von echten Geräten möglich | Test mit echten Meshtastic-Knoten (40C3) |
| NFC nur im Simulator geprüft | Treiber, Reichweite und Kartenemulation (Antwortzeiten) am Gerät unbekannt | Bring-up Schritt 11 |
| Interner SRAM wird knapp (WLAN + LoRa + UI + WAMR) | Abstürze, Allokationsfehler | strikte Quoten, große Puffer ins PSRAM, früh messen; `mc_tasks` legt Stacks noch im internen SRAM an, PSRAM-Stacks folgen |
| WAMR-Interpreter langsam für UI | träge Apps | UI-Logik im OS, Apps liefern nur Daten und Widgets; AOT später prüfen |
| Akkulaufzeit bei WLAN und LoRa im Hintergrund | Gerät hält nur Stunden | Power-Dienst mit Light Sleep, `BACKGROUND` nur auf Freigabe |
| Das Paket-Werkzeug `spore` kommt aus dem OS-Repo | ein Katalog-Build braucht beide Repos nebeneinander | dokumentiert in [Erste-Schritte](Erste-Schritte) |

## Wichtige Entscheidungen

| Thema | Entscheidung | Begründung |
| --- | --- | --- |
| Lizenz | OS ab 0.26.0 GPL-3.0-or-later mit Zusatzerlaubnis für WASM-Apps; SDK, Apps, MeshCore-App MIT | der E-Paper-Treiber übernimmt GPL-Code; Apps bleiben frei in der Lizenzwahl |
| Repos | drei Repos für OS, SDK und Katalog, dazu je ein Repo pro App | Katalog-PRs berühren das OS-Repo nicht; App-Versionen sind unabhängig |
| App-API | Widget-Baum, Pixelpuffer nur mit `CANVAS` | das OS steuert den E-Paper-Refresh, schnell trotz WASM |
| WAMR | Interpreter, AOT erst bei Bedarf | weniger Komplexität am Anfang |
| UI | LVGL mit eigenem E-Paper-Flush | erprobt, von Lichen genutzt |
| Oberfläche | „Moospolster“ | weich und rund, ein Punktraster wurde verworfen |
| Signaturschlüssel | der geheime Schlüssel liegt nie in einem Repo; Ziel ist Signieren nur im CI (bis dahin lokal) | Schlüssel nicht verteilen, Pakete passen zum Quellcode |
| CI | nur lokal per Pre-Push-Hook | kein GitHub-Workflow nötig |

Weitere Entscheidungen stehen in den `STATUS.md`-Dateien der Repos und unter [Architektur](Architektur).

## Zum Weiterlesen

- Architektur und Schichten: [Architektur](Architektur)
- Prüfen auf der Hardware: [Hardware-PaperMono](Hardware-PaperMono)
- Mitarbeit: [Repos-und-Mitarbeit](Repos-und-Mitarbeit)
