# Dateien und SD-Karte

Der Dateisystem-Dienst `mc_fs` (L3) ist der einzige Besitzer der microSD-Karte; diese Seite beschreibt Pfade, Ordner, die Rechte von Apps und die Bücher.

## Überblick

| Thema | Stand |
| --- | --- |
| Karte | microSD, FAT (lange Namen, UTF-8), auf dem Gerät über SDMMC mit 4 Bit; das OS formatiert nie eine Karte (`format_if_mount_failed = false`) |
| OS-Pfade | beginnen mit dem Laufwerk: `/sd/apps/<id>/app.spore`; auf dem Gerät hängt die Karte unter `/sdcard` |
| Host/Simulator | ein Ordner steht für die Karte (`--sd DIR`) |
| Ohne Karte | das OS läuft, aber nur mit eingebauten Apps; Dateifunktionen liefern `MC_ERR_NOT_SUPPORTED`; der Mesh-Verlauf bleibt nur bis zum Neustart im RAM |
| Karte wechseln | ab Mosscode 0.37 im Betrieb: das Gerät prüft den Kartenschalter (TF_DET am IO-Expander) jede Sekunde (zwei gleiche Lesungen), siehe „Karte im Betrieb wechseln“. Vorher nur beim Boot |
| Interner Flash | die Datenpartition `storage` (LittleFS, 8000 KiB, Komponente `joltwallet/littlefs`) hängt seit OS 0.36.0 beim Start unter `/flash` (leer oder unlesbar: wird formatiert); ab Mosscode 0.37 liegen dort die MeshCore-Kontakte (`/flash/mesh/contacts.bin`); Kandidaten für mehr: Schriften; Einstellungen und die Mesh-Identität liegen im NVS. Im Simulator steht `--flash DIR` für das Volume |

## Karte im Betrieb wechseln (ab Mosscode 0.37)

- **Karte raus:** Das OS hängt sie aus und schaltet ihren Strom ab. Store-Apps verschwinden vom Startbildschirm; eine laufende App bleibt, ihre Dateizugriffe scheitern. Sprach- und Tastaturpakete von der Karte fallen weg, die Sprache fällt auf Englisch zurück.
- **Karte rein:** Das OS hängt sie ein; Apps und Pakete sind wieder da.
- **Mesh-Verläufe** (MeshCore und Meshtastic): Kam die Karte erst nach dem Start, führt das OS die gespeicherten Nachrichten (bei Meshtastic auch die Knoten) mit denen seit dem Start zusammen: ältere zuerst, gespeicherte bekommen neue Nummern. War die Karte schon beim Start da, wird nur nachgeschrieben.
- **Simulator:** Die Taste `c` nimmt die Karte heraus bzw. steckt sie wieder ein.

## Datenquote und Belegung (ab Mosscode 0.37)

Das Manifest-Feld `data_kib` (optional) legt fest, wie viel Platz der Datenordner `/sd/data/<id>/` haben darf, in KiB. Standard ist 65536 (64 MiB), höchstens 4 GiB. Es zählen alle Dateien im Ordner zusammen; ersetzt eine Datei eine alte, zählt nur ihre neue Größe. Darüber liefert Schreiben `MC_ERR_QUOTA`. Eingebaute Apps haben keine Grenze. `mc_fs_usage` (Recht `SD`, `mc_fs_usage_t`, 8 Byte) liefert `used_kib` und `quota_kib`.

## Ordner auf der Karte

In den OS-Pfaden steht vorn `/sd`; auf der Karte selbst liegen die Ordner im Wurzelverzeichnis.

| Ordner (OS-Pfad) | Inhalt | Wer |
| --- | --- | --- |
| `/sd/apps/<id>/` | installierte Store-Apps: `app.spore` und `app.sig`; `.prev/` mit der Vorgängerversion nach einem Update; im Entwicklermodus auch entpackte Apps (`app.json`, Modul, `assets/`) | Paketdienst, Store |
| `/sd/store/` | Katalog `index.json` mit `index.json.sig` und die `.spore`-Pakete daneben | Store (lesen) |
| `/sd/data/<id>/` | eigene Dateien einer App; wird mit der App gelöscht (außer „Daten behalten“) | die App selbst |
| `/sd/books/` | gemeinsamer Ordner für Textdateien, Apps lesen nur | der Nutzer legt Dateien ab |
| `/sd/mesh/log.bin` | Nachrichtenverlauf von MeshCore (200 Nachrichten, 3 s nach der letzten Änderung gesichert) | Mesh-Dienst |
| `/flash/mesh/contacts.bin` | MeshCore-Kontakte (LittleFS auf dem internen Flash, ab Mosscode 0.37; nicht auf der Karte) | Mesh-Dienst |

Die MeshCore-App nutzt in ihrem Datenordner `/sd/data/os.mosscode.meshcore/` zwei Dateien: `meshcore-export.json` (Export und Import von Identität und Einstellungen) und `clipboard.txt` (Links, die sie von dort liest, siehe [MeshCore](MeshCore)).

Den Ordner `/backup/` für Sicherungen von Identität und WLAN-Daten, den der Architekturplan nennt, gibt es noch nicht. Die MeshCore-Identität sicherst du mit dem Export in der MeshCore-App.

## Pfade und Namen

Ein Pfad besteht aus Abschnitten (Segmenten). Jeder Abschnitt darf jedes druckbare Zeichen (auch UTF-8) enthalten, außer `/ \ : * ? " < > |`. Er darf nicht `.` oder `..` heißen, nicht mit einem Leerzeichen beginnen und nicht mit einem Leerzeichen oder Punkt enden. So kann ein Pfad sein Laufwerk nie verlassen.

| Grenze | Wert |
| --- | --- |
| Pfadlänge | 128 Zeichen einschließlich NUL |
| Länge eines Abschnitts | 64 Byte einschließlich NUL (also 63 Byte) |
| Tiefe unter dem Laufwerk | 8 Abschnitte |
| Dateien, die eine sortierte Liste betrachtet | 128 je Ordner |

Dateien werden **ganz oder gar nicht** geschrieben: Das OS schreibt erst `<datei>.tmp` und tauscht sie dann ein. Das Dateisystem-API hat außerdem einen Schreiber für Stücke (`mc_fs_writer_*`, für spätere Downloads) mit `commit` und `abort`.

Die Dateinamen in Paketen (`.spore`) sind strenger: nur `[A-Za-z0-9._-]`, höchstens zwei Ebenen, siehe [Store-und-Spores](Store-und-Spores).

Beim Ersetzen einer Datei sichert der Dateidienst die bisherige Fassung und legt eine Wiederherstellungsmarkierung an. Beim nächsten Einhängen der Karte werden unterbrochene Ersetzungen wiederhergestellt oder abgeschlossen; eine nur halb geschriebene Markierung (dann wurde noch nichts verschoben) wird entfernt. Die Endungen `.mcfsbak` und `.mcfsjournal` sind für neue Schreibziele reserviert; vorhandene Dateien mit diesen Endungen bleiben lesbar und löschbar; beim Schreiben muss für die Markierung zusätzlich Platz im Dateinamen und Pfad bleiben. Die Wiederherstellung setzt ein lesbares Dateisystem voraus.

## Rechte und Dateien für Apps

Apps mit dem Recht `SD` nutzen vier Funktionen (im SDK `mc_fs_*`, im Gate `mc_gate_fs_*`), siehe [SDK-Referenz](SDK-Referenz):

| Bereich | Konstante | Zugriff |
| --- | --- | --- |
| eigener Ordner `/sd/data/<id>/` | `MC_FS_DATA` | lesen, schreiben, löschen, auflisten |
| gemeinsamer Ordner `/sd/books/` | `MC_FS_BOOKS` | nur lesen und auflisten |

- Die App nennt nur einfache Dateinamen (ohne `/`), bis 63 Byte. Pfade außerhalb ihres Ordners sind nicht erreichbar.
- `mc_fs_list` nennt Datei Nummer *n*, nach Namen sortiert (Ordner fehlen). Nach der letzten Datei kommt `MC_ERR_NOT_FOUND`.
- `mc_fs_write` ersetzt die Datei vollständig.
- Eine **Speicherquote** für den Datenordner gibt es noch nicht (offene Aufgabe).
- Die Dateien im Paket einer App (`assets/`) liest `mc_asset_read` ohne Recht, siehe [Canvas-und-Assets](Canvas-und-Assets).
- Den Zugriff prüft das Gate gegen die Rechte der App; WebAssembly-Apps können außerhalb ihres Speichers nichts lesen oder schreiben.

## Bücher

Der Ordner `/sd/books/` ist für Bücher gedacht: EPUB (`.epub`) und UTF-8-Textdateien (`.txt`). Der eingebaute **Leser** (siehe [Apps](Apps#leser)) zeigt sie seitenweise an und legt je Kapitel einen Seitencache in seinem Datenordner `/sd/data/os.mosscode.reader/` ab (`<Buch>-s<Kapitel>-<Generation>.fibp`; neu gesetzt, wenn Schriftgröße oder Schrift wechseln). Die Bücherliste zeigt bis zu 24 Bücher.
- Für den Simulator liegt das Beispielbuch `Vom Moos.txt` im Demo-Katalog.

![Bücher im Leser](images/14-leser-buecher.png)
![Eine Seite im Leser](images/15-leser-seite-1.png)

Noch offen: EPUB, Seitenzahlen.

Einstellungen erhalten getrennte Namensräume mit Prüfung der Besitzer-ID. Einstellungen ausgelieferter Apps und OS-Dienste bleiben im bisherigen Namensraum. Ältere Einstellungen anderer Apps bleiben gespeichert, werden aber nicht automatisch übernommen, weil der bisherige Hash ihren Besitzer nicht eindeutig belegt.
