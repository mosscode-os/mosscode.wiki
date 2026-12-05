# MeshCore

Das OS ist ein MeshCore-Client (ein „Companion“ ohne Telefon): Der Mesh-Dienst `mc_mesh` betreibt einen Knoten und die eingebaute App „MeshCore“ bedient ihn; diese Seite beschreibt Aufbau, Funktionen und Funkeinstellungen.

> **Stand:** Alles läuft im Simulator (zwei Knoten über simulierten Funk, ein Echo-Partner). Der LoRa-Treiber (SX1262) ist auf dem Gerät **ungeprüft**; TCXO, Antennenschalter und die DIO2-Umschaltung sind Annahmen. Anmelden, Status, Telemetrie, Regionen, Konsole und Raum-Beiträge folgen dem Quelltext von Repeater und Raum-Server (MeshCore 1.18.0), sind aber nur gegen einen Test-Server im Host-Test geprüft, nicht gegen echte Firmware.

![Chats](images/30-meshcore-chats-mit-echo.png)

## Aufbau

| Teil | Aufgabe |
| --- | --- |
| `mc_meshcore` (L0) | die MeshCore-Bibliothek (Version `companion-v1.18.0`) ohne Arduino-Kern: Ein kleiner Shim in `components/mc_meshcore/shim/` bringt die wenigen nötigen Typen mit, der Zufall kommt aus `mc_random` |
| `mc_drv_sx1262` (L2) | LoRa-Treiber über RadioLib 7.8.1 mit der ESP-IDF-Schicht, SPI3 |
| `mc_radio` (L3) | einziger Besitzer des Funks: gespeicherte Einstellungen, Sendezeit nach der Semtech-Formel, Statistik |
| `mc_mesh` (L3, C++) | ein Chat-Knoten: Identität, Name, Kontakte, Kanäle, Nachrichten |
| App „MeshCore“ (L6) | Bedienung; Repo [meshcore-app](https://github.com/mosscode-os/meshcore-app), eingebunden als Submodul `apps/app_meshcore` |

Der Knoten läuft im OS, nicht in der App: Er hört auch, während die App geschlossen ist (im Ruhezustand stehen allerdings alle Tasks still). Apps teilen ihn über das Gate (Rechte `LORA_RX` zum Lesen und `LORA_TX` zum Senden, Kanäle und Kontakte ändern). Funkeinstellungen lesen alle Apps, ändern dürfen nur Apps mit `SYSTEM`. Der Knoten **leitet keine Pakete weiter**.

Die Identität (Ed25519) entsteht beim ersten Start und bleibt in den Einstellungen, ebenso der Name (Standard `Mosscode-XXXX`), bis zu 32 Kontakte und die eigenen Kanäle. Ab Mosscode 0.37 liegen die Kontakte auf dem Flash-Volume (`/flash/mesh/contacts.bin`, LittleFS) statt im 24-KiB-NVS; der alte NVS-Eintrag wird nach dem ersten Speichern gelöscht. Die Identität bleibt im NVS. Neue Identitäten meiden öffentliche Schlüssel mit `00` oder `FF` am Anfang (in MeshCore reserviert). Den Nachrichtenverlauf (200 Nachrichten) sichert das OS auf der SD-Karte (`/sd/mesh/log.bin`, 3 s nach der letzten Änderung); ohne Karte bleibt er nur bis zum Neustart. Ab Mosscode 0.37 darf die Karte im Betrieb gewechselt werden: Kam sie erst nach dem Start, führt das OS die gespeicherten Nachrichten mit denen seit dem Start zusammen (siehe [Dateien-und-SD-Karte](Dateien-und-SD-Karte)).

Schlägt das Speichern von Kontakten oder Verlauf fehl, versucht der Dienst es erneut, solange er läuft. Die Identität nutzt der Knoten nie ungesichert: Bei Lese- oder Schreibfehlern im Speicher (NVS) wartet der Start auf ein erfolgreiches Speichern, und ein Import speichert, bevor er die Identität umschaltet. Eine fehlende Identität unterscheidet der Start von einem Lesefehler; die NVS-Partition löscht das OS bei Initialisierungsfehlern nicht mehr von selbst. Ein Verlust der Stromversorgung vor einer erfolgreichen Speicherung kann die noch ausstehenden Änderungen verlieren.

Es läuft immer nur eine Funk-App: Wer im Store Meshtastic installiert, ersetzt damit MeshCore (die Daten bleiben), und umgekehrt; siehe [Meshtastic](Meshtastic).

MeshCore ist optional: Die App ist ab Werk installiert, im Store aber entfernbar und wieder installierbar. Entfernen hält den Mesh-Dienst an; ohne „Daten behalten“ löscht es Identität, Kontakte, Kanäle, Einstellungen und Verlauf (siehe [Apps](Apps)).

## Funkeinstellungen

Alle Geräte im Netz brauchen dieselbe Frequenz, Bandbreite und denselben Spreizfaktor (SF); der Coding Rate (CR) betrifft nur das Senden. Die Einstellungen stehen im OS unter Einstellungen → Funk (siehe [Oberflaeche-und-Shell](Oberflaeche-und-Shell)).

| Einstellung | Wert |
| --- | --- |
| Standard | **EU/UK schmal** (MeshCore-Standard): 869,618 MHz, 62,5 kHz, SF8, CR 4/5 |
| Voreinstellung 2 | Portugal 868: 869,618 MHz, 62,5 kHz, SF7, CR 4/6 |
| Eigene Werte | Eingabe `MHz kHz SF`, z. B. `869,618 62,5 8` (Komma oder Punkt) |
| Sendeleistung | 22, 17, 14 oder 10 dBm (Bereich des Treibers: −9 bis 22 dBm) |
| Anzeige | Frequenz, Bandbreite, SF, Leistung; empfangene und gesendete Pakete, RSSI und SNR des letzten Pakets |

Es gibt nur Voreinstellungen, die in den MeshCore-Quellen stehen; die übrigen verteilt MeshCore über einen Server, deshalb gibt es dafür eigene Werte statt geratener Voreinstellungen. Änderungen wirken ohne Neustart.

![Funk-Einstellungen](images/42-einstellungen-funk.png)

## Chats

Die Startseite der App zeigt die Chats: den öffentlichen Kanal oben, sonst nach der letzten Nachricht sortiert, mit Symbol oder Initialen, Zähler ungelesener Nachrichten und Filter.

- **Direktnachrichten** mit Zustellbestätigung: höchstens 3 Versuche, der letzte als Flut (an alle); Zustände „gesendet“, „zugestellt“, „fehlgeschlagen“; erneut senden ist möglich.
- **Kanalnachrichten:** Wiederholungen durch Repeater, die der Knoten hört, werden gezählt.
- **Empfangene Nachrichten** tragen Sprünge (Hops), SNR, Zeit und Weg; eine Erwähnung `@[Name]` wird erkannt.
- **Chatansicht:** Kopfzeile (öffnet die Details), Sprechblasen mit Zeit, Weg und Zustand, Datums- und „Ungelesen“-Trenner, Seiten, Entwürfe und Schnellnachrichten als Chips (Standard unter anderem „OK“, „Bin unterwegs“, „Alles gut hier“; änderbar).
- **Nachrichten-Details:** Weg, SNR, Wiederholungen, erneut senden, antworten mit Erwähnung, Absender blockieren, löschen.
- **Suche** über alle Nachrichten.
- **Eingabe:** Nachrichten tippst du in einem mehrzeiligen Textfeld. Eine MeshCore-Nachricht fasst höchstens 160 Byte (in einem Kanal abzüglich „Name: “ vor dem Text). Ist der Text länger, hält die App ihn mit einem Hinweis zurück, statt ihn abzuschneiden.

![Chats](images/19-meshcore-chats.png)
![Chat](images/28-meshcore-chat.png)
![Nachrichten-Details](images/29-meshcore-nachricht.png)

## Kanäle

Es gibt vier Slots; Slot 0 ist der öffentliche Kanal. Drei weitere sind frei:

| Eingabe | Ergebnis |
| --- | --- |
| `#name` | Hashtag-Kanal: Schlüssel = SHA-256 des Namens; jede MeshCore-App findet ihn unter diesem Namen |
| `Name Schlüssel` | tritt einem privaten Kanal bei (Base64-Schlüssel, 16 oder 32 Byte) |
| `Name` allein | legt einen neuen privaten Kanal mit Zufallsschlüssel an; die App zeigt ihn zum Weitergeben |

Kanäle liegen in festen Slots, damit eine Nachricht ihren Kanal behält, auch wenn andere entfernt werden. Je Kanal gibt es Einstellungen:

- umbenennen, **teilen** als QR-Code und Link `meshcore://channel/add`,
- Mitteilungen: alle, nur Erwähnungen, keine,
- Aufbewahrung: immer, 1, 7 oder 30 Tage (nur Nachrichten mit plausibler Zeit ab 2025 werden gelöscht),
- **Bereich** des Kanals: „wie das Gerät“ (Standard), „ohne“ (`*`) oder eine eigene Region, siehe [Bereich](#bereich-region),
- Teilnehmer, blockierte Absender (bis zu 8 Namen), Verlauf löschen, Kanal entfernen.

![Kanal-Einstellungen](images/32-meshcore-kanal.png)

![Kanal mit eigenem Bereich](images/86-meshcore-kanal-bereich.png)
![Kanal als QR-Code](images/33-meshcore-kanal-qr.png)

## Kontakte

Kontakte erscheinen, wenn ihre Advert-Pakete ankommen („Neuer Kontakt: …“ als Mitteilung, abschaltbar). Die Liste hat Filter (Typ, Favoriten), Sortierung und Suche; bei voller Liste (32) gibt es höchstens stündlich eine Mitteilung.

- **Details:** Schlüssel, Weg, Position, Favorit, stumm, Ping, Trace, Weg von Hand, Weg zurücksetzen, **teilen** als QR-Code und Link `meshcore://contact/add`, vergessen (kommt mit dem nächsten Advert wieder).
- **Hinzufügen** über Name, öffentlichen Schlüssel (64 Hex-Zeichen) und Typ (Chat, Repeater, Raum, Sensor), oder über Links.
- **Ping** ist eine Telemetrie-Anfrage per Flut wie in der MeshCore-App: findet den Weg, die Antwort enthält die Akkuspannung.
- **Trace** läuft über den bekannten Weg und zurück und zeigt den SNR je Sprung. Er braucht einen bekannten Weg aus 1-Byte-Hashes mit mindestens einem Repeater; ein Trace mit echten Repeatern ist ungetestet.
- **Weg von Hand:** Eingabe der Repeater-Hashes (z. B. `A1 7F`) oder `direkt`.

Das Gerät hat keine Kamera: QR-Codes lassen sich zeigen, aber nicht scannen. Links kommen stattdessen über die Datei `clipboard.txt` im Datenordner der App (`/sd/data/os.mosscode.meshcore/`, ein Link je Zeile, `meshcore://contact/add` und `meshcore://channel/add`); „Von der Karte laden“ liest sie, „Auf die Karte kopieren“ schreibt den geteilten Link dorthin. Ein Schlüssel (64 Hex-Zeichen) lässt sich auch direkt eingeben.

![Kontakte](images/20-meshcore-kontakte.png)
![Kontakt hinzufügen](images/21-meshcore-kontakt-hinzufuegen.png)
![Kontakt-Details](images/24-meshcore-kontakt.png)
![Ping](images/25-meshcore-ping.png)
![Trace](images/22-meshcore-repeater-trace.png)
![Kontakt als QR-Code](images/27-meshcore-kontakt-qr.png)

## Repeater, Räume und Sensoren

Wie in der MeshCore-App lassen sich Repeater, Räume und Sensoren **verwalten** (Verwaltung je Kontakt):

| Funktion | Beschreibung |
| --- | --- |
| Anmelden | mit Passwort (bis 15 Zeichen) oder als Gast; Sitzungen bleiben bis zum Abmelden. Eine Anmeldung ohne Antwort heißt „falsches Passwort oder nicht erreichbar“, denn MeshCore-Server antworten auf ein falsches Passwort gar nicht |
| Status | Akku, Laufzeit, Pakete, Signal |
| Telemetrie | Cayenne LPP: Akku, Position, Sensoren, bis zu 12 Werte; geht für alle Kontakte |
| Regionen | fragt ab, für welche Bereiche ein Repeater Floods weitergibt; mit Übernahme als eigener Bereich. „Regionen verwalten“ legt Regionen auf dem Repeater an, entfernt und speichert sie (für Admins; die App schickt dazu `region put`, `region remove` und `region save` über die Konsole) |
| Nachbarn | die Repeater, die ein Repeater direkt hört, die zuletzt gehörten zuerst (bis 24), mit SNR und Zeit seit dem letzten Empfang |
| Zugriffsliste | wer sich an einem Repeater oder Raum anmelden darf, mit Rechten (nur für Admins) |
| Konsole | Befehle an Repeater und Räume für Admins, mit Schnellbefehlen; Befehl und Antwort stehen im Verlauf (ohne Mitteilung, nie ungelesen) |
| Raum-Beiträge | nach dem Anmelden schickt ein Raum seine Beiträge; sie erscheinen im Chat des Raums mit ihrem Autor |

Status und Telemetrie gibt es erst nach dem Anmelden (auch als Gast), weil Server nur ihrer Zugriffsliste antworten.

![Verwaltung eines Repeaters](images/23-meshcore-repeater-verwaltung.png)
![Telemetrie](images/26-meshcore-telemetrie.png)

### Telemetrie des eigenen Knotens

Der eigene Knoten antwortet auf eine Telemetrie-Anfrage immer mit dem Akku und, wenn „Position mitsenden“ an ist und danach gefragt wird, mit der Position (LPP GPS). Rechte je Kontakt wie in der MeshCore-App gibt es nicht.

## Bereich (Region)

Ein **Bereich** gibt allen Floods (auch Adverts, ACKs und Anfragen) den Transport-Code einer Region mit: ein HMAC-SHA256 mit dem Schlüssel aus `#name`, wie bei MeshCores Regionen. Repeater mit Regionen geben solche Floods dann weiter, wenn sie den Bereich kennen. Der Bereich des Geräts gilt für alle Floods (wie `default_scope` der MeshCore-Companion-Firmware). Je Kanal lässt er sich überschreiben: leer = der des Geräts, `*` = ohne Bereich, sonst eine eigene Region; die Nachrichten dieses Kanals tragen dann deren Transport-Code. Der Kanalbereich steht in den Kanal-Einstellungen und im Export. Erlaubt sind Buchstaben, Ziffern, `-`, `_`, `.`; ein führendes `#` ist optional. Eingabe in den Einstellungen („Bereich, z. B. de-by“), entfernen mit „Bereich entfernen“.

![Bereich](images/18-meshcore-bereich.png)

## Positionen

„Positionen“ listet die Kontakte mit Position nach Entfernung und 8-teiliger Richtung (N, NO, O, …) von der eigenen Position; „1 ohne Position“ zählt die ohne. Die Rechnung ist eine flache Näherung ohne `libm`. Es gibt bewusst **keine Karte**: Ohne WLAN gibt es keine Kartenkacheln, und eine Liste braucht kein neues Widget. Die eigene Position wird von Hand eingegeben (Breite, Länge).

![Positionen](images/31-meshcore-positionen.png)

## Einstellungen der App

- Name des Knotens,
- eigene Position und „Position mitsenden“ (Adverts tragen sie dann),
- automatisch bekannt machen: nie, 1, 6, 12 oder 24 Stunden,
- Bereich,
- Bekanntmachen: im ganzen Netz oder nur bei direkten Nachbarn (Zero-Hop),
- der eigene Kontakt als QR-Code,
- **Exportieren und Importieren** mit Rückfrage.

![Einstellungen der App](images/17-meshcore-einstellungen.png)

## Export und Import

Das OS schreibt und liest die Datei `meshcore-export.json` im Datenordner der App auf der Karte; die App sieht den privaten Schlüssel nie (der Puffer wird danach überschrieben).

- **Export:** Identität (mit privatem Schlüssel!), Name, Einstellungen, Kanäle mit Einstellungen, Kontakte mit Flags und Position, Blockierte.
- **Import:** führt zusammen: Kontakte und Kanäle kommen hinzu, ein neuer privater Schlüssel macht den Knoten zum exportierten (Kontakte bleiben, Sitzungen enden). Die Datei darf auch nur einen privaten Schlüssel enthalten (128 Hex-Zeichen), wie ihn die MeshCore-App exportiert.
- Braucht die Rechte `LORA_TX` und `SD` zusammen.

Bewahre die Exportdatei sicher auf: Wer sie hat, kann sich als dein Knoten ausgeben.

## Mitteilungen

Neue Nachrichten erscheinen als Mitteilung auf dem Startbildschirm. Einstellbar je Kanal (alle, nur Erwähnungen, keine) und je Kontakt (stumm), für neue Kontakte (abschaltbar) und bei voller Kontaktliste. Konsolenzeilen lösen nie eine Mitteilung aus.

## Noch nicht umgesetzt

Gegenüber der Android-App fehlen: QR-Codes scannen (keine Kamera) und eine Karte als Grafik. Offen ist außerdem das Weiterlaufen im Ruhezustand (nach Strommessung). Meshtastic gibt es als Alternative, siehe [Meshtastic](Meshtastic).

## Im Simulator

Mehrere Simulatoren auf einem Rechner funken über UDP-Multicast miteinander (siehe [Simulator](Simulator)). `mc_mesh_echo` ist ein Knoten ohne Bildschirm, der sich alle 5 s bekannt macht und jede Direktnachricht mit „Echo: …“ beantwortet; die Demo startet ihn mit. Ein Host-Test mit zwei Knoten prüft den Ablauf.

## Für App-Entwickler

WebAssembly-Apps erreichen den Knoten über die Funktionen aus Gate-ABI 0.8 (Kontakte, Nachrichten, Kanäle, Senden, Advert, Name, Funkeinstellungen lesen) und seit Gate-ABI 0.21 auch über die aus 0.9 bis 0.11 (Nachrichten- und Kontaktdetails, Kanal-Einstellungen mit Bereich, Ping, Trace, Anmelden, Abfragen, Konsole, Export und Import; 31 Importe); ein Beispiel ist das [Funkbuch](Apps). Siehe [SDK-Referenz](SDK-Referenz) und [Gate-und-Capabilities](Gate-und-Capabilities).
