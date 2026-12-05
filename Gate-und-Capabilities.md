# Gate und Capabilities

Das Gate (Schicht L4) ist die einzige Tür, durch die eine App mit dem System spricht; es prüft jeden Aufruf gegen die Rechte der App, diese Seite beschreibt Gate, App-Kontext, Capabilities, Quoten und die Versionen der Gate-ABI.

## Das Gate

- Eine Ops-Tabelle (`mc_gate_ops_t`) verbindet jede Gate-Funktion mit dem Dienst, der sie ausführt. Der Boot füllt sie einmal und **versiegelt** das Gate; ein zweiter Versuch scheitert. Fehlt ein Eintrag, liefert die Funktion `MC_ERR_NOT_SUPPORTED`.
- Das Gate trennt zwei Header: `mc_gate.h` ist die App-API, `mc_gate_os.h` die Seite des OS. Apps dürfen nur `mc_gate.h`, `mc_caps.h` und `mc_base.h` einbinden (die Schichtprüfung erzwingt das, siehe [Architektur](Architektur)).
- WebAssembly-Apps erreichen das Gate über Importe aus dem Modul `env`; `mc_wasm` bildet sie auf dieselben Funktionen ab und prüft jeden Zeiger gegen den Speicher der App.
- Fehlt der App ein Recht, liefert der Aufruf `MC_ERR_DENIED`, das Gate zählt die Ablehnung und schreibt eine Logzeile der Form `<app>: <op> denied, missing <RECHT>`.

## App-Kontext

Wenn die Shell eine App startet, öffnet sie über `mc_gate_app_open` einen **App-Kontext** (`mc_app_t`). Er hält das Manifest (ID, Name, Version, Rechte, Quoten, Stack, Symbol) und die Speicher-Quote der App. Jeder Gate-Aufruf nennt den Kontext. Höchstens 16 Kontexte sind gleichzeitig offen, eine App-ID nur einmal. Endet die App, schließt `mc_gate_app_close` den Kontext: Die Shell räumt ihre Seite auf, und alles, was die App aus ihrer Quote nicht freigegeben hat, gibt `mc_mem_release_all` zurück (mit einer Warnung im Log).

Das Manifest einer eingebauten App ist ein C-Struct (`mc_app_manifest_t`), das einer Store-App die Datei `app.json`, siehe [App-Entwicklung](App-Entwicklung).

## Capabilities

Eine Capability ist ein Bit in einer 32-Bit-Maske. Die App nennt sie im Manifest, das Gate prüft sie bei jedem Aufruf. Es gibt 16 Rechte:

| Recht | Bedeutung | Stand im Gate |
| --- | --- | --- |
| `LORA_TX` | über Funk senden; Namen, Adverts, Kanäle, Kontakte, Einstellungen des Mesh-Knotens ändern; sich an Repeatern anmelden | genutzt |
| `LORA_RX` | Mesh-Knoten lesen: Kontakte, Nachrichten, Kanäle, Ergebnisse von Ping und Abfragen | genutzt |
| `NFC` | NFC-Karten lesen, beschreiben und nachahmen | genutzt (ab 0.19), siehe [NFC](NFC) |
| `NET` | ins Internet (WLAN) | genutzt (ab Gate-ABI 0.23: `mc_gate_net_get`), siehe [Netz-und-Updates](Netz-und-Updates) |
| `BT` | Bluetooth nutzen | reserviert |
| `SD` | Dateien auf der microSD-Karte: eigener Ordner lesen und schreiben, `books` lesen | genutzt |
| `SECRETS` | auf Schlüssel und Passwörter zugreifen | reserviert |
| `NOTIFY` | Mitteilungen anzeigen; Wecker und Timer stellen | genutzt |
| `BACKGROUND` | im Hintergrund weiterlaufen, wenn der Nutzer die App verlässt | von der Shell ausgewertet |
| `SENSORS` | Lage- und Zeitsensoren (IMU, RTC) lesen | reserviert |
| `AUDIO` | Mikrofon und Summer nutzen | reserviert |
| `FRONTLIGHT` | Frontlicht lesen und steuern | genutzt |
| `EPD_REFRESH` | einen Voll-Refresh auslösen | genutzt |
| `CANVAS` | eigenes Bild über den ganzen Bildschirm statt Widget-Baum | genutzt (Gate-ABI 0.12) |
| `SYSTEM` | Systeminformationen, Funkeinstellungen ändern, Ruhezustand, Ausschalten, Entwicklermodus, Sprache wechseln (`lang_set`, nur C-Apps); ab Gate-ABI 0.23 WLAN schalten und OS-Updates | genutzt |
| `INSTALL` | Apps installieren, aktualisieren und entfernen (Store); ab Gate-ABI 0.23 den Katalog aus dem Netz laden | genutzt |

Im Store-Dialog erscheint jedes Recht als verständlicher Satz. Kritische Rechte (`LORA_TX`, `SECRETS`, `BACKGROUND`, `SYSTEM`, `INSTALL`) stehen oben, siehe [Store-und-Spores](Store-und-Spores).

Ohne Recht sind frei: Sprache und Texte lesen (`lang_get`, `app_text`, `text`, `lang_info`), der eigene Schlüssel-Wert-Speicher, Laufzeit und Ortszeit, die Widget-Oberfläche, Akku-Info, Funkeinstellungen **lesen**, Dateien im eigenen Paket.

Die Rechte jeder einzelnen Funktion stehen in der [SDK-Referenz](SDK-Referenz). Für eingebaute C-Apps sind Capabilities ein Fehler- und Audit-Schutz, keine Sicherheitsgrenze; für WebAssembly-Apps sind sie dagegen durchgesetzt.

In einer Manifest-Liste `caps` lassen sich die Namen aus der Tabelle verwenden. Unbekannte Namen weist das OS ab.

## Quoten und Grenzen

| Was | Wert |
| --- | --- |
| Speicher-Quote je App | `psram_kib` und `internal_kib` aus dem Manifest; das Gate verweigert Anfragen darüber (`mc_gate_mem_alloc` liefert NULL), statt den Speicher zu erschöpfen |
| WebAssembly-App | `psram_kib` (16 bis 4096) muss Modul und den linearen Speicher von 64 KiB abdecken; der OS-Speicher der Laufzeit hat die Quote `os.wasm` |
| Task-Stack | `stack_kib` (4 bis 64, Standard 8); WebAssembly-Apps bekommen mindestens 16 KiB, weil der Interpreter auf dem App-Task läuft |
| Eigenes Bild (Canvas) | 480 × 800 Byte = 375 KiB PSRAM je Bild, Quote `os.canvas` für 2 gleichzeitig |
| Widgets | höchstens 64 je App-Seite (bis Gate-ABI 0.15: 48) |
| Gleichzeitige App-Kontexte | 16 |
| Angemeldete Apps | Shell 32, WebAssembly-Host 32, Pakete auf der Karte 24 |
| Tasks im Task-Buch | 24 |
| Paket auf der SD-Karte | höchstens 4 MiB |

Die Quote gilt je App-ID; `mc_mem` bucht jeden Block mit Besitzer.

## Gate-ABI

Die Gate-ABI hat eine Versionsnummer `MAJOR.MINOR` (derzeit **0.20**, `MC_GATE_ABI_MAJOR` und `MC_GATE_ABI_MINOR` in `mc_gate.h`). Das Feld `os_min` im Manifest einer Store-App nennt die kleinste ABI, deren Funktionen die App nutzt. Das OS blendet im Store Apps mit zu hohem `os_min` aus („Braucht eine neuere Mosscode-Version“) und startet sie nicht. Neue Funktionen kommen dazu; die Größen der Strukturen sind Teil der ABI und auf beiden Seiten mit `_Static_assert` festgehalten. Weil sich das Projekt in der Beta befindet (`0.x`), kann sich auch bestehendes noch ändern: Beim Übergang von 0.6 auf 0.7 ersetzte `mesh_send_channel` die Funktion `mesh_send_public`.

| ABI | Inhalt | OS-Version |
| --- | --- | --- |
| 0.1 | Grundstock: Schlüssel-Wert-Speicher, Laufzeit, Mitteilungen, Speicher in der Quote, Voll-Refresh; später im selben Stand: Ortszeit, Frontlicht, Systeminfo, Widget-Baum mit Ereignissen (Text bis Eingabefeld), WebAssembly-Apps | ab 0.2.0 |
| 0.2 | Entwicklermodus und App-Store (`devmode_*`, `store_*`, Recht `INSTALL`) | 0.13.0 (der Entwicklermodus selbst erschien schon in 0.12.0) |
| 0.3 | Energie: `power_info`, `power_set_idle`, `power_sleep` | 0.14.0 |
| 0.4 | Dateien (`fs_*`, Recht `SD`) und Seiten-Widget `MC_UI_PAGE` | 0.15.0 |
| 0.5 | Wecker und Timer (`alarm_*`, `timer_*`, Recht `NOTIFY`) | 0.16.0 |
| 0.6 | Mesh (MeshCore): Knoten lesen, Kontakte, Nachrichten, senden, Advert, Name | 0.18.0 |
| 0.7 | Mesh-Kanäle, Kontakte vergessen, Funkeinstellungen (`radio_get`, `radio_set`) | 0.19.0 |
| 0.8 | WebAssembly-Importe für Frontlicht, Systeminfo, Voll-Refresh, Akku, Wecker und Timer, Mesh-Knoten und Funkeinstellungen (lesen) | 0.20.0 |
| 0.9 | Mesh-Details: gelesen/ungelesen, Wiederholungen, Kontakt-Details und -Flags, Kanal-Einstellungen, Blockieren, Ortszeit eines Zeitstempels (`time_from_epoch`) | 0.21.0 |
| 0.10 | Widgets Karte, Sprechblase, Auswahlleiste, Chips, Trenner, Bild, QR-Code; Symbole und Zähler an Zeilen (`ui_set_icon`); Mesh: Kontakt per Schlüssel, eigene Position, automatisches Bekanntmachen, Weg von Hand, Ping, Trace | 0.22.0 |
| 0.11 | Mesh: Anmelden an Repeater und Räume, Status, Telemetrie, Regionen, Befehle, Raum-Beiträge, Bereich (Flood-Scope), Export und Import | 0.23.0 |
| 0.12 | Canvas (`canvas_*`, Recht `CANVAS`, Ereignis `MC_UI_EV_TAP`) und Dateien im Paket (`asset_*`, frei) | 0.24.0 |
| 0.13 | Ausschalten (`power_off`, Recht `SYSTEM`) | 0.25.0 |
| 0.14 | Sprachen: `lang_get`, `app_text`, `text`, `lang_info` (frei), `lang_set` (Recht `SYSTEM`, nur C); WebAssembly-Importe `mc_lang_get` und `mc_text`; Sprachpakete | 0.27.0 |
| 0.15 | Tastaturen: `kbd_info` (frei), `kbd_set_active` (Recht `SYSTEM`), beide nur für C-Apps; Katalogeinträge mit `is_keyboard` und `layout`; Tastaturpakete | 0.28.0 |
| 0.16 | Anzeige: `display_info` (frei: Refresh-Art, Grenze und Zahl der Teil-Refreshs), `display_set_mode` (Recht `SYSTEM`), beide nur für C-Apps; bis zu 64 Widgets je Seite (vorher 48) | 0.30.0 |
| 0.17 | `fs_writer_open/append/close` (Datei im Datenordner in Stücken schreiben, Recht `SD`), `canvas_pages` (Seitenmodus der Leinwand, Recht `CANVAS`), beide nur für C-Apps | 0.31.0 |
| 0.18 | Meshtastic: `mc_gate_mt_*` (Info, Einstellungen, Knoten, Anfragen, Traceroute, Kanäle mit Link, Senden, Nachrichten), nur für C-Apps; Feld `managed` in `mc_gate_radio_t` | 0.32.0 |
| 0.19 | NFC: `mc_gate_nfc_*` (Status, Suchen, NDEF lesen und schreiben, Blöcke lesen und schreiben, Karte nachahmen, Nachahmen beenden), Recht `NFC`; auch als WebAssembly-Importe `mc_nfc_*` | 0.33.0 |
| 0.20 | Widget `MC_UI_TEXTAREA` (mehrzeiliges Eingabefeld, bis 500 Zeichen), für C- und WebAssembly-Apps | 0.35.0 |
| 0.21 | Mesh: Bereich je Kanal (`scope` in den Kanal-Einstellungen), Abfragearten `MC_GATE_MESH_REMOTE_ACCESS` (Zugriffsliste, nur Admins) und `_NEIGHBOURS` (Nachbarn eines Repeaters, bis 24); Bilder aus Dateien (`MC_UI_IMAGE` mit `asset:`/`file:`) und `mc_gate_ui_set_image`; Widget `MC_UI_TABS` (Tab-Leiste); Store: `mc_gate_store_rollback` (vorherige Version wiederherstellen, Recht `INSTALL`, nur C); WebAssembly-Importe für die Mesh-Funktionen aus 0.9 bis 0.11 | 0.36.0 |
| 0.22 | Zeit stellen (`mc_gate_time_set`, Recht `SYSTEM`); Mehrzahlformen (`mc_gate_text_n`); Datenquote (`data_kib`, `mc_fs_usage`, `MC_ERR_QUOTA`); `mc_gate_display_set_crisp` (Scharfe Schrift); WebAssembly-Importe `mc_time_set`, `mc_text_n`, `mc_fs_usage`, `mc_power_*`, `mc_radio_set`, `mc_devmode_*`, `mc_store_*`, `mc_lang_*`, `mc_kbd_*`, `mc_display_*` | ab 0.37 |
| 0.23 | Netz und Updates: `mc_gate_net_get` (Download, Recht `NET`), `mc_net_info` (frei), WLAN schalten, suchen, verbinden, vergessen (Recht `SYSTEM`); `mc_gate_store_refresh` (Katalog aus dem Netz, Recht `INSTALL`); `mc_gate_ota_info/check/install/restart` (OS-Update, Recht `SYSTEM`); alles auch als WebAssembly-Importe `mc_net_*`, `mc_store_refresh`, `mc_ota_*`; Strukturen `mc_net_t` 56, `mc_net_ap_t` 36, `mc_ota_t` 48 Byte; Apps ohne `BACKGROUND` werden beim Verlassen pausiert statt beendet | ab 0.38 |

Nicht alle Funktionen stehen WebAssembly-Apps offen:

| Funktionsgruppe | C-Apps | WebAssembly |
| --- | --- | --- |
| Alles aus 0.1 bis 0.8 (ohne die Gruppen unten) | ja | ja |
| Widgets aus 0.10, `ui_set_icon` | ja | ja |
| `MC_UI_TEXTAREA` (0.20) | ja | ja |
| `MC_UI_TABS`, Bilder aus Dateien, `ui_set_image` (0.21) | ja | ja |
| Canvas und Dateien im Paket (0.12) | ja | ja |
| Mesh-Details, Werkzeuge, Server, Export/Import (0.9 bis 0.11) | ja | ja, seit 0.21 (31 Importe; die MeshCore-App bleibt trotzdem eine eingebaute C-App) |
| `power_set_idle`, `power_sleep`, `power_off`, `radio_set` | ja | nein, ab 0.22 ja |
| Entwicklermodus (`devmode_*`) und Store (`store_*`) | ja | nein, ab 0.22 ja |
| `lang_get`, `app_text` (als `mc_lang_get`, `mc_text`), 0.14 | ja | ja |
| `text` (Tabellen aus `strings.tsv`; WebAssembly ab 0.22 als `mc_text_n`), `lang_info`, `lang_set` (0.14) | ja | nein, ab 0.22 ja |
| `kbd_info`, `kbd_set_active` (0.15) | ja | nein, ab 0.22 ja |
| `display_info`, `display_set_mode` (0.16) | ja | nein, ab 0.22 ja |
| `fs_writer_*`, `canvas_pages` (0.17) | ja | nein |
| `mc_gate_mt_*` (0.18) | ja | nein |
| `mc_gate_nfc_*` als `mc_nfc_*` (0.19) | ja | ja |
| `store_rollback` (0.21) | ja | nein, ab 0.22 ja |

Ab Gate-ABI 0.22 (Mosscode 0.37, SDK 0.16.0) stehen die in der Tabelle mit „ab 0.22 ja“ markierten Gruppen auch WebAssembly-Apps offen (Rechte: `SYSTEM` für Zeit, Energie, Funk, Entwicklermodus und das Setzen von Sprache, Tastatur und Anzeige; `INSTALL` für den Store; Lesen von Sprachen, Tastaturen und Anzeige ist frei; Größen siehe [SDK-Referenz](SDK-Referenz)). Das SDK-Header-Define steht im veröffentlichten Stand auf 0.21: 0.14 brachte die Importe `mc_lang_get` und `mc_text` (siehe [SDK-Referenz](SDK-Referenz) und [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen)), 0.15 bis 0.18 brachten keine WebAssembly-Importe, 0.19 bringt die Importe `mc_nfc_*`, 0.20 das Widget `MC_UI_TEXTAREA` (ohne neue Importe), 0.21 die Importe `mc_ui_set_image`, `mc_time_from_epoch` und die 31 Mesh-Importe sowie das Widget `MC_UI_TABS`.

Ab Gate-ABI 0.23 (Mosscode 0.38, SDK 0.17) kommen die Netz-, Store-Refresh- und OTA-Funktionen als WebAssembly-Importe dazu (`mc_net_*`, `mc_store_refresh`, `mc_ota_*`; Rechte `NET`, `INSTALL`, `SYSTEM`). Details: [Netz-und-Updates](Netz-und-Updates) und [SDK-Referenz](SDK-Referenz).

## Meshtastic und der Funk (0.18)

Die Funktionen `mc_gate_mt_*` bedienen den Meshtastic-Dienst (siehe [Meshtastic](Meshtastic)): `info`, `prefs`/`set_prefs`, `node`/`node_find`/`node_set_flags`/`node_remove`, `request`, `traceroute`/`trace`, `announce`, `channel`/`channel_set`/`channel_new`/`channel_remove`/`channel_url`/`channel_import`, `send_channel`/`send_direct`, `message`/`mark_read`/`message_delete`/`chat_clear`/`resend`. **Lesen** braucht `LORA_RX`, alles andere `LORA_TX`.

Neu für alle Apps ist `mc_gate_radio_t.managed`: Ist es gesetzt, gehört der Funk gerade Meshtastic, und `radio_set` liefert `MC_ERR_INVALID_STATE`.

## NFC (0.19)

Alle acht Funktionen `mc_gate_nfc_status`, `_scan`, `_ndef_read`, `_ndef_write`, `_block_read`, `_block_write`, `_emulate` und `_emulate_stop` brauchen das Recht `NFC`. Die Strukturen haben feste Größen (48, 8 und 8 Byte). Das Schreiben gefährlicher Blöcke lehnt das OS ab (`MC_ERR_INVALID_ARG`), ein falscher MIFARE-Schlüssel gibt `MC_ERR_DENIED`, eine andere App als die, die scannte, bekommt `MC_ERR_INVALID_STATE`. Details: [NFC](NFC) und [SDK-Referenz](SDK-Referenz).

## Ereignisse

Eine App holt Ereignisse mit `mc_gate_ui_next_event` aus ihrer Warteschlange: `CLICK`, `CHANGE`, `FOREGROUND`, `BACKGROUND`, `QUIT` und (ab 0.12) `TAP`. Die Widget-Arten und Details stehen unter [Oberflaeche-und-Shell](Oberflaeche-und-Shell).

Ab Mosscode 0.38 gilt: Apps ohne `BACKGROUND` bekommen beim Verlassen `BACKGROUND` statt sofort `QUIT` (sie werden pausiert, siehe [Architektur](Architektur)); `FOREGROUND` kommt beim erneuten Öffnen.
