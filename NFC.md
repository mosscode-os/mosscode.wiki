# NFC

NFC läuft als Dienst im OS: `mc_nfc` besitzt den NFC-Chip des PaperMono, die eingebaute App „NFC“ bedient ihn; diese Seite beschreibt Funktionen, unterstützte Karten, Schutz, Kartenemulation, Entscheidungen und Grenzen.

> **Stand:** Alles läuft im Simulator (drei simulierte Karten, ein simuliertes Telefon). Der Treiber ist auf dem Gerät **ungeprüft**; weder Lesen noch Schreiben noch die Kartenemulation wurden mit echter Hardware, echten Karten oder einem echten Telefon getestet.

![NFC-App: Start](images/72-nfc-start.png)

## Was es kann

Das PaperMono hat einen ST25R3916 (NFC-Frontend von ST) am System-I2C. Der Chip liest und beschreibt Karten und Anhänger und kann selbst eine Karte sein. Mosscode nutzt das für:

- **Lesen:** Typ, UID und Inhalt einer Karte; Links als QR-Code; Speicheransicht mit Blockeditor.
- **Schreiben:** Text, Link oder Kontakt auf eine Karte, oder die Karte leeren.
- **Nachahmen:** Das Gerät ist eine NTAG215, die ein Telefon liest.
- **Gerätetest:** eine NFC-Zeile prüft, ob der Chip antwortet und liest eine aufgelegte Karte (siehe [Apps](Apps#gerätetest)).

Das Recht dafür heißt `NFC` (ein Recht für Lesen, Schreiben und Nachahmen); der Rechte-Dialog im Store sagt „Darf NFC-Karten lesen, beschreiben und nachahmen“, siehe [Gate-und-Capabilities](Gate-und-Capabilities).

## Aufbau

| Teil | Aufgabe |
| --- | --- |
| `mc_drv_st25r3916` (L2, C++, nur Gerät) | Treiber auf Basis von **M5Unit-NFC** von M5Stack |
| `mc_nfc` (L3, C) | der Dienst; einziger Besitzer des Chips |
| `mc_ndef` (L0, C) | NDEF-Nachrichten lesen und bauen; auch für Apps nutzbar |
| Gate-ABI 0.19 | `mc_gate_nfc_*` für C-Apps, `mc_nfc_*` als WebAssembly-Importe, Recht `NFC` |
| App „NFC“ (L6) | Bedienung, ID `os.mosscode.nfc`, Version 0.2.0, braucht `NFC` |

Der Chip hängt am System-I2C (Adresse 0x50, Interrupt GPIO 6, Enable/Reset über den M5IOE1), siehe [Hardware-PaperMono](Hardware-PaperMono).

## Die App „NFC“

Der Start bietet drei Wege:

- **Karte lesen** (Karte oder Anhänger an die Rückseite halten)
- **Auf Karte schreiben** (Text, Link oder Kontakt)
- **Karte nachahmen** (ein Telefon liest das Gerät wie eine Karte)

Ist der Chip nicht da, steht „Dieses Gerät hat kein NFC.“; ahmt gerade eine andere App eine Karte nach, steht „NFC ist belegt“.

### Karte lesen

Die App zeigt Typ, UID, Technik und Speicher, darunter den Inhalt: Text (mit Sprache), Link, Kontakt oder andere Datensätze. Mit „Andere Karte lesen“ geht es weiter.

![Gelesene Karte](images/73-nfc-karte-gelesen.png)

Ein **Link** öffnet sich als QR-Code („Mit der Kamera eines Telefons öffnen.“).

![Link als QR-Code](images/74-nfc-link-qr.png)

„**Speicher ansehen**“ zeigt die Blöcke in Seiten zu 16 (Hex und lesbare Zeichen), mit „← Vorige“, „Nächste →“ und „Neu lesen“. Geschützte Blöcke tragen ein Schloss. Ein Block lässt sich als Hex überschreiben: antippen, Hex eintragen, zweimal tippen („Sicher? Noch einmal tippen.“). Bei MIFARE Classic gibt es ein Feld für den Schlüssel (12 Hex-Zeichen, leer = `FFFFFFFFFFFF`) und die Wahl „Schlüssel A“ oder „Schlüssel B“; ein falscher Schlüssel zeigt „kein Zugriff mit diesem Schlüssel“.

![Speicheransicht](images/75-nfc-speicher.png)
![MIFARE Classic mit eigenem Schlüssel](images/76-nfc-classic-schluessel.png)

### Auf Karte schreiben

Ein Formular mit „Text“, „Link“ oder „Kontakt“:

- **Text:** ein mehrzeiliges Textfeld (bis 500 Zeichen; eine NTAG215 fasst rund 490 Byte), wird mit der Sprache des Geräts geschrieben.
- **Link:** `https://…`.
- **Kontakt:** vCard 3.0 mit Name, Telefon und E-Mail.

„Schreiben“ fordert dann auf, die Karte ans Gerät zu halten („Geschrieben auf …“). „Karte leeren“ schreibt einen leeren Datensatz. Das Formular merkt sich den letzten Inhalt, je Feld im Schlüssel-Wert-Speicher der App. Passt der Inhalt nicht, nennt die App Größe und Platz; zu schnell weggenommene Karten melden „Die Karte war zu schnell weg“.

![Schreiben](images/77-nfc-schreiben.png)
![Geschrieben](images/78-nfc-geschrieben.png)

### Karte nachahmen

Dasselbe Formular; „Starten“ macht das Gerät zu einer NTAG215, die ein Telefon an der Rückseite liest. Die App zeigt „Wartet auf ein Telefon …“, „Wird gerade gelesen“ und „n-mal gelesen“. Die Nachahmung endet mit „Beenden“ oder wenn die App geschlossen wird.

![Nachahmen](images/79-nfc-nachahmen.png)
![Vom Telefon gelesen](images/80-nfc-nachahmen-gelesen.png)

## Unterstützte Karten

| Karte | Was geht |
| --- | --- |
| NTAG21x, MIFARE Ultralight (NDEF Typ 2) | NDEF und Blöcke (je 4 Byte) |
| MIFARE Classic | Blöcke (je 16 Byte, mit Schlüssel); NDEF nur, wenn M5Unit-NFC es für die Karte meldet |
| ISO-DEP (Typ 4) | NDEF, wenn die Bibliothek es unterstützt |
| ISO 15693 (NFC-V, z. B. ICODE) | NDEF Typ 5 und Blöcke (meist 4 Byte) |
| NFC-B, FeliCa | nur erkannt (Typ, ID) |

Eine leere NTAG oder Ultralight formatiert der Dienst vor dem ersten Schreiben selbst. Die Suche probiert NFC-A, dann NFC-V, NFC-B und FeliCa und dauert höchstens 5 s.

## Geschützte Blöcke

Der Dienst lehnt das Schreiben von Blöcken ab, die eine Karte für immer sperren oder zerstören könnten (`MC_ERR_INVALID_ARG`); dafür gibt es bewusst keinen Weg:

- NTAG und Ultralight: Seiten 0 bis 3 (UID, Lock-Bytes, Capability Container) und alles nach dem Nutzerspeicher (Dynamic Lock, Konfiguration, Passwort)
- MIFARE Classic: Block 0 und alle Sector Trailer

Die App zeigt solche Blöcke mit Schloss und meldet „Block n ist geschützt: Schreiben könnte die Karte sperren oder unbrauchbar machen.“

## Kartenemulation

Das Gerät ahmt eine **NTAG215** nach (540 Byte, NDEF bis 491 Byte) mit einer zufälligen UID (beginnt mit 0x04, NXP) bei jedem Start. Telefone lesen eine NTAG215 ohne zusätzliche App. MIFARE Classic kann der ST25R3916 laut ST nicht nachahmen (Paritätsbits).

- Eine App zur Zeit; währenddessen ist das Lesen gesperrt (`MC_ERR_INVALID_STATE`).
- Die Emulation läuft in einem eigenen Task des Dienstes mit niedriger Priorität (1) in Scheiben von 50 ms, damit Anzeige und Apps flüssig bleiben.
- **Kein Ruhezustand** während der Emulation: Der Task meldet alle 3 s Aktivität, denn ein schlafendes Gerät antwortet dem Telefon nicht (siehe [Energie](Energie)). Sie startet nur auf Wunsch und endet mit der App.

## Entscheidungen

| Frage | Entscheidung | Grund |
| --- | --- | --- |
| Treiber | **M5Unit-NFC** (MIT) mit M5UnitUnified, M5Utility, M5HAL (alle MIT), als Submodule in `third_party/` | eigener Treiber von M5Stack für genau diesen Chip; kann NFC-A/B/F/V, MIFARE Classic (Crypto1), NDEF und Emulation; ESP-IDF ohne Arduino |
| ST RFAL | **nicht** verwendet | Die Lizenz (SLA0052) verbietet in Klausel 5, die Software unter eine Open-Source-Lizenz (ausdrücklich GPL) zu bringen, und bindet sie in Klausel 4 an ST-Chips. Das ist mit dem OS unter GPL-3.0 unvereinbar; eine Zusatzerlaubnis wie `LICENSE-EXCEPTION` hilft nicht, weil fremder GPL-Code im OS steckt (siehe [Lizenzen](Lizenzen)) |
| Speicher im M5-Code | `heap_caps_*` wird auf `malloc`/`free` umgeleitet | Speicher gehört `mc_mem` (Symbolprüfung) |
| Rechte | ein Recht `NFC` für Lesen, Schreiben und Nachahmen | der Rechte-Dialog nennt alle drei |
| Gefährliche Blöcke | der Dienst lehnt sie ab | siehe oben |
| Feld | nach jedem Aufruf aus | Strom: Jeder Aufruf schaltet ein, aktiviert die Karte neu, schaltet aus |

## Dienst und Gate

Der Dienst `mc_nfc` (`mc_nfc.h`):

- `mc_nfc_scan(owner, timeout, &tag)` sucht bis zu 5 s und merkt sich die Karte als aktuelle Karte des Besitzers; weitere Aufrufe arbeiten auf ihr, eine andere App bekommt `MC_ERR_INVALID_STATE`.
- `mc_nfc_ndef_read/write` lesen und schreiben die NDEF-Nachricht ohne TLV (den packt der Treiber ein und aus); zu große Nachrichten ergeben `MC_ERR_FULL`.
- `mc_nfc_block_read/write` einzelne Blöcke; MIFARE Classic braucht einen Schlüssel (NULL = Schlüssel A `FFFFFFFFFFFF`), ein falscher gibt `MC_ERR_DENIED`.
- `mc_nfc_emulate_start/stop/status`; `mc_nfc_release(owner)` beendet beim App-Ende die Emulation.

Das Gate (ABI 0.19, Recht `NFC`) hat `mc_gate_nfc_status`, `_scan`, `_ndef_read`, `_ndef_write`, `_block_read`, `_block_write`, `_emulate` und `_emulate_stop`; dieselben Funktionen gibt es als WebAssembly-Importe `mc_nfc_*`. Siehe [Gate-und-Capabilities](Gate-und-Capabilities) und [SDK-Referenz](SDK-Referenz).

## Für App-Entwickler

- Jede App mit dem Recht `NFC` kann scannen, lesen, schreiben und nachahmen, auch WebAssembly-Apps (`os_min` in `app.json`: `"0.19"`, SDK ab 0.12.0).
- `mc_ndef` liest und baut NDEF-Nachrichten (`mc_ndef_next`, `mc_ndef_text`, `mc_ndef_uri`, `mc_ndef_writer_*`, `mc_ndef_add_text/uri/mime`, TLV-Hilfen). Sie steht **C-Apps im OS** zur Verfügung; WebAssembly-Apps nutzen ab SDK 0.13.0 dieselben Namen über `#include "mosscode_ndef.h"` (`mc_ndef_next`, `mc_ndef_count`, `mc_ndef_kind`, `mc_ndef_text`, `mc_ndef_uri`, `mc_ndef_vcard_get`, `mc_ndef_writer_init`, `mc_ndef_add_text/uri/vcard/mime`, `mc_ndef_add`); das braucht kein Recht und keinen OS-Aufruf, siehe [SDK-Referenz](SDK-Referenz).
- Ob das Gerät NFC hat, sagt `ready` in `mc_nfc_status`.

## Simulator

`sim/sim_nfc.c` simuliert drei Karten: eine NTAG215 mit Text und Link, eine MIFARE Classic 1K (Sektor 15 mit eigenem Schlüssel `4D4F53534344`) und eine ICODE SLIX (formatiert, leer). Tasten im Simulator ([Simulator](Simulator)):

- `n` legt die nächste Karte auf (zuletzt keine),
- `p` lässt ein simuliertes Telefon die nachgeahmte Karte lesen.

Der Host-Test `test_nfc.c` prüft Dienst und Bibliothek ([CI-und-Tests](CI-und-Tests)). Die Demo prüft Lesen, QR-Code, Speicher, geschützte Blöcke, den fremden Schlüssel, Schreiben und Zurücklesen, Kontakt-Emulation und die NFC-Zeile im Gerätetest (Bilder 72 bis 80).

## Grenzen und offene Punkte

- **Alles am Gerät ungeprüft**, Checkliste in `docs/bringup.md` (Abschnitt 11): I2C-Adresse, Enable-Pin, Interrupt, Reichweite, die Umschaltung zwischen Leser und Emulation (`config.emulation` zur Laufzeit) und ob die Antwortzeiten der Emulation reichen; Tests mit NTAG, MIFARE Classic, ISO 15693, Android und iPhone.
- Stromaufnahme messen (Feld an beim Suchen, Emulation mit aktivem Warten).
- Die Emulation kennt nur NTAG215 (kein MIFARE Classic, keine Typ-4-Karte).
- NFC-B und FeliCa werden nur erkannt.
