# SDK-Referenz

Diese Seite listet alle Funktionen aus [`sdk/include/mosscode.h`](https://github.com/mosscode-os/sdk/blob/main/include/mosscode.h) nach Themen, jeweils mit der Gate-ABI, ab der es sie gibt (`os_min` in `app.json`), und dem Recht, das sie brauchen.

Alle Funktionen sind Importe aus dem Modul `env`. Fast alle liefern `mc_err_t` (`MC_OK` = 0, negativ = Fehler). Wo ein Wert ≥ 0 eine Zahl ist (Länge, Größe), steht es dabei. Das Muster einer App steht unter [App-Entwicklung](App-Entwicklung); die Rechte unter [Gate-und-Capabilities](Gate-und-Capabilities).

## Fehlercodes

| Konstante | Wert | Bedeutung |
| --- | --- | --- |
| `MC_OK` | 0 | in Ordnung |
| `MC_ERR_INVALID_ARG` | -1 | ungültiges Argument, auch ein ungültiger Zeiger |
| `MC_ERR_INVALID_STATE` | -2 | in diesem Zustand nicht möglich |
| `MC_ERR_NO_MEM` | -3 | kein Speicher |
| `MC_ERR_DENIED` | -4 | Recht fehlt |
| `MC_ERR_QUOTA` | -5 | Quote überschritten |
| `MC_ERR_NOT_FOUND` | -6 | nicht gefunden (z. B. Datei, freier Kanal-Slot, Uhr nicht gestellt) |
| `MC_ERR_NOT_SUPPORTED` | -7 | nicht vorhanden, z. B. kein Display, keine SD-Karte |
| `MC_ERR_BUF_TOO_SMALL` | -8 | Puffer zu klein |
| `MC_ERR_FULL` | -9 | voll (z. B. alle Kanal-Slots) |
| `MC_ERR_IO` | -10 | Ein-/Ausgabefehler |
| `MC_ERR_TIMEOUT` | -11 | keine Antwort rechtzeitig |
| `MC_ERR_CRASHED` | -12 | App endete mit Trap oder wurde zwangsbeendet |

## App-Rahmen

| Name | Bedeutung |
| --- | --- |
| `MC_APP_MAIN` | exportiert `int32_t app_main(void)`; `return MC_OK;` am Ende |
| `MC_IMPORT(name)` | Attribut für Importe (nur im Header) |
| `MC_GATE_ABI_MAJOR`, `MC_GATE_ABI_MINOR` | ABI-Version des Headers (derzeit 0.21) |

## Oberfläche (frei, kein Recht)

| Funktion | ABI | Beschreibung |
| --- | --- | --- |
| `mc_ui_add(parent, kind, text, *out_id)` | 0.1 | Widget am Ende von `parent` anlegen (`MC_UI_ROOT` oder eine Liste/Karte) |
| `mc_ui_set_text(id, text)` | 0.1 | Text ändern (bei `MC_UI_QR` den Inhalt) |
| `mc_ui_set_value(id, value)` | 0.1 | Wert setzen: Schalter 0/1, Balken und Regler 0 bis 100, Auswahl, Sprechblasen-Seite, Zähler an einer Zeile, Schriftgröße von `MC_UI_PAGE` |
| `mc_ui_get_value(id, *out)` | 0.1 | Wert lesen (bei `MC_UI_PAGE`: Zahl der gezeigten Bytes) |
| `mc_ui_get_text(id, buf, size)` | 0.1 | Text eines Eingabefelds oder Textwidgets, NUL-terminiertes UTF-8; `MC_ERR_BUF_TOO_SMALL`, wenn er nicht passt (Puffer mit `MC_UI_INPUT_BUF` = 241 Byte) |
| `mc_ui_remove(id)` | 0.1 | Widget samt Kindern entfernen |
| `mc_ui_next_event(*ev, timeout_ms)` | 0.1 | nächstes Ereignis holen; `MC_UI_WAIT_FOREVER` wartet ohne Frist; `MC_ERR_TIMEOUT`, wenn keines kam |
| `mc_ui_set_icon(id, icon)` | 0.10 | rundes Symbol (`MC_ICON_*`) oder bis zu 2 Buchstaben vorn an Zeile, Button oder Schalter; `""` entfernt es |
| `mc_ui_set_image(id, w, h, px, len)` | 0.21 | ersetzt das Bild eines `MC_UI_IMAGE` durch Pixel wie beim Canvas (2 Bit je Pixel, höchstens `MC_IMAGE_MAX_W` × `MC_IMAGE_MAX_H` = 448 × 800), siehe [Bilder](#bilder-ab-021) |

**Widget-Arten:**

| Konstante | Wert | ABI |
| --- | --- | --- |
| `MC_UI_TEXT` | 1 | 0.1 |
| `MC_UI_HEADING` | 2 | 0.1 |
| `MC_UI_BUTTON` | 3 | 0.1 |
| `MC_UI_SWITCH` | 4 | 0.1 |
| `MC_UI_LIST` | 5 | 0.1 |
| `MC_UI_LIST_ITEM` | 6 | 0.1 |
| `MC_UI_PROGRESS` | 7 | 0.1 |
| `MC_UI_SLIDER` | 8 | 0.1 |
| `MC_UI_BIG` | 9 | 0.1 |
| `MC_UI_INPUT` | 10 | 0.1 |
| `MC_UI_PAGE` | 11 | 0.4 |
| `MC_UI_CARD` | 12 | 0.10 |
| `MC_UI_BUBBLE` | 13 | 0.10 |
| `MC_UI_CHOICE` | 14 | 0.10 |
| `MC_UI_CHIPS` | 15 | 0.10 |
| `MC_UI_DIVIDER` | 16 | 0.10 |
| `MC_UI_IMAGE` | 17 | 0.10 |
| `MC_UI_QR` | 18 | 0.10 |
| `MC_UI_TEXTAREA` | 19 | 0.20 |
| `MC_UI_TABS` | 20 | 0.21 |

Bedeutung, Werte und Ereignisse jedes Widgets: [Oberflaeche-und-Shell](Oberflaeche-und-Shell). Konstanten: `MC_UI_ROOT` = 0, `MC_UI_WAIT_FOREVER` = `0xFFFFFFFF`, `MC_UI_INPUT_MAX_CHARS` = 80, `MC_UI_INPUT_BUF` = 241, `MC_UI_TEXTAREA_MAX_CHARS` = 500, `MC_UI_TEXTAREA_BUF` = 1501.

**Ereignisse** (`mc_ui_event_t`: `kind`, `id`, `value`):

| Konstante | Wert | Bedeutung |
| --- | --- | --- |
| `MC_UI_EV_CLICK` | 1 | Widget angetippt (`id`; bei `MC_UI_CHIPS` ist `value` der Index, bei `MC_UI_PAGE` die x-Position in Prozent) |
| `MC_UI_EV_CHANGE` | 2 | Wert geändert (`value`) |
| `MC_UI_EV_FOREGROUND` | 3 | die App ist wieder sichtbar |
| `MC_UI_EV_BACKGROUND` | 4 | der Nutzer hat die App verlassen; sie darf weiterarbeiten (mit `BACKGROUND`) |
| `MC_UI_EV_QUIT` | 5 | die App soll bald enden: aus `app_main` zurückkehren |
| `MC_UI_EV_TAP` | 6 | Tipp auf das Canvas, `value` = `x << 16 \| y` (ab 0.12) |

**Symbole** für `mc_ui_set_icon` (Zeichenketten, die der Header bereitstellt): `MC_ICON_SETTINGS`, `HOME`, `LIST`, `BELL`, `EDIT`, `FILE`, `REFRESH`, `CHECK`, `CLOCK`, `BOOK`, `TOWER`, `COMMENT`, `USER`, `HASHTAG`, `SEARCH`, `SEEDLING`, `STAR`, `TRASH`. Das Symbol für den Startbildschirm ist dagegen ein Name in `app.json` (`icon`).

## System und Zeit

| Funktion | ABI | Recht | Beschreibung |
| --- | --- | --- | --- |
| `void mc_log(text)` | 0.1 | frei | eine Zeile ins Log des OS |
| `mc_notify(text)` | 0.1 | `NOTIFY` | Mitteilung in der Statusleiste |
| `int32_t mc_kv_get(key, buf, size)` | 0.1 | frei | eigener Schlüssel-Wert-Speicher; liefert die Länge (≥ 0) oder einen Fehler; Schlüssel 1 bis 15 Zeichen; der Speicher gehört der vollständigen App-ID; andere Apps kommen nicht heran, auch wenn ihre ID zufällig denselben internen Speichernamen ergäbe |
| `mc_kv_set(key, buf, size)` | 0.1 | frei | Wert speichern |
| `int64_t mc_time_now_ms()` | 0.1 | frei | Millisekunden seit dem Start |
| `mc_time_local(*out)` | 0.1 | frei | Ortszeit (`mc_datetime_t`: `year`, `month`, `day`, `hour`, `minute`, `second`, `weekday`, Montag = 0); `MC_ERR_NOT_FOUND`, solange die Uhr nicht gestellt ist |
| `mc_time_set(*in)` | 0.22 | `SYSTEM` | stellt die Uhr (`mc_datetime_t`, Jahre 2025 bis 2099, Wochentag rechnet das OS); auf dem Gerät auch in die RTC. Die Eingabe in der Einstellungen-App steht unter [Oberflaeche-und-Shell](Oberflaeche-und-Shell) |
| `mc_frontlight_set(on, level)` | 0.8 | `FRONTLIGHT` | Frontlicht an/aus, Helligkeit 1 bis 100 % |
| `mc_frontlight_get(out[2])` | 0.8 | `FRONTLIGHT` | füllt zwei `int32`: an (0/1) und Helligkeit |
| `mc_display_full_refresh()` | 0.8 | `EPD_REFRESH` | ganzer Bildschirm neu, mit Flackern (gegen Geisterbilder) |
| `mc_sysinfo(*out)` | 0.8 | `SYSTEM` | OS-Version, ABI, Laufzeit, Zahl der Apps und Mitteilungen (36 Byte) |
| `mc_power_info(*out)` | 0.8 | frei | Akku in Prozent und Millivolt (`-1` = unbekannt), „lädt“ (1, 0, -1), Wartezeit bis zum Ruhezustand in Sekunden (12 Byte) |

Mehr zu Akku und Ruhezustand: [Energie](Energie).

## Dateien (Recht `SD`, ab 0.4)

Bereiche: `MC_FS_DATA` = 0 (eigener Ordner, lesen und schreiben) und `MC_FS_BOOKS` = 1 (gemeinsamer Ordner `/books`, nur lesen). Namen sind einfache Dateinamen, höchstens 63 Byte (`MC_FS_NAME_MAX` = 64). Mehr: [Dateien-und-SD-Karte](Dateien-und-SD-Karte).

| Funktion | Beschreibung |
| --- | --- |
| `int32_t mc_fs_read(area, name, offset, buf, size)` | liest bis `size` Byte ab `offset`; liefert die Zahl der gelesenen Bytes oder einen Fehler |
| `int32_t mc_fs_size(area, name)` | Größe der Datei oder Fehler |
| `int32_t mc_fs_list(area, index, name, name_size)` | Datei Nummer `index`, nach Namen sortiert; `MC_ERR_NOT_FOUND` hinter der letzten |
| `mc_fs_write(name, data, len)` | ersetzt eine Datei im eigenen Ordner (ganz oder gar nicht) |
| `mc_fs_remove(name)` | löscht eine Datei im eigenen Ordner |
| `mc_fs_usage(*out)` | 0.22 | `SD` | Belegung des eigenen Datenordners: `used_kib` und `quota_kib` (`mc_fs_usage_t`, 8 Byte); Quote per `data_kib` im Manifest, siehe [Dateien-und-SD-Karte](Dateien-und-SD-Karte) |

## Bilder (ab 0.21)

`MC_UI_IMAGE` zeigt je nach Text:

| Text | Bild |
| --- | --- |
| `moos` | das eingebaute Moospolster |
| `asset:NAME` | eine `.mci`-Datei aus `assets/` des Pakets |
| `file:NAME` | eine `.mci`-Datei im Datenordner der App (Recht `SD`) |
| `""` | ein leeres Bild, das `mc_ui_set_image` füllt |

Das OS lädt die Datei selbst; große Bilder brauchen keinen Speicher der App. Eine `.mci` hat den Kopf „MCI2“, Breite und Höhe (je 16 Bit), danach die Zeilen mit 2 Bit je Pixel; höchstens 448 × 800 Pixel, vier Graustufen. Das Werkzeug `tools/mci.py` des SDK macht sie aus PNG oder PGM (ohne Zusatzpakete; `--width`/`--height` skalieren, `--no-dither` schaltet das Rastern aus, gut für Zeichnungen):

```sh
tools/mci.py logo.png apps/meine-app/assets/logo.mci --width 200
```

`os_min` ist `"0.21"`. Siehe auch [Oberflaeche-und-Shell](Oberflaeche-und-Shell).

## Dateien im Paket (ab 0.12, frei)

| Funktion | Beschreibung |
| --- | --- |
| `int32_t mc_asset_read(name, offset, buf, size)` | liest aus einer Datei, die die App in `assets/` ihres Pakets mitbringt; Name wie im Paket, ohne `assets/` |
| `int32_t mc_asset_size(name)` | Größe der Datei; `MC_ERR_NOT_FOUND` bei unbekanntem Namen |

Siehe [Canvas-und-Assets](Canvas-und-Assets).

## Canvas (Recht `CANVAS`, ab 0.12)

Konstanten: `MC_CANVAS_W` = 480, `MC_CANVAS_H` = 800, Stufen `MC_CANVAS_BLACK` = 0, `MC_CANVAS_DARK` = 1, `MC_CANVAS_LIGHT` = 2, `MC_CANVAS_WHITE` = 3.

| Funktion | Beschreibung |
| --- | --- |
| `mc_canvas_show(on)` | 1 zeigt das Canvas statt der Widget-Seite, 0 die Seite wieder; das Canvas startet weiß |
| `mc_canvas_draw(x, y, w, h, px, len)` | kopiert `w × h` Pixel nach `x/y`: 2 Bit je Pixel, der linkeste in den hohen Bits, jede Zeile beginnt auf einem neuen Byte (`(w + 3) / 4` Byte); `len` ist die Größe von `px`. Teile außerhalb werden abgeschnitten |
| `mc_canvas_fill(x, y, w, h, level)` | füllt ein Rechteck mit einer Stufe |
| `mc_canvas_flush()` | bringt auf den Bildschirm, was seit dem letzten Flush gezeichnet wurde; das OS wählt den Refresh |

## Sprachen (ab 0.14, frei)

Deutsch und Englisch sind im OS, weitere Sprachen kommen als Sprachpakete. Die App bringt ihre Texte in `assets/strings.txt` mit (Abschnitte `[de]`, `[en]`, …; Zeilen `schlüssel=Text`; Escapes `\n` und `\\`; Platzhalter `{1}` bis `{9}`). Details: [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen).

| Funktion | Beschreibung |
| --- | --- |
| `int32_t mc_lang_get(buf, size)` | Code der aktiven Sprache (z. B. `de`); liefert die Länge oder einen Fehler |
| `int32_t mc_text(key, buf, size)` | Text zu `key` in der aktiven Sprache: erst aus dem Sprachpaket (Abschnitt mit der App-ID), dann aus `strings.txt` in der aktiven Sprache, Englisch, Deutsch. Nicht gefunden: der Schlüssel selbst im Puffer und `MC_ERR_NOT_FOUND` |
| `const char *mc_tr(key)` | Hilfsfunktion des SDK: wie `mc_text`, in einem von 8 reihum genutzten Puffern zu 160 Byte |
| `mc_text_fmt(buf, size, vorlage, …)` | Hilfsfunktion des SDK: setzt die Platzhalter `{1}` bis `{9}` der Vorlage durch die folgenden Zeichenketten ein, zum Beispiel `mc_text_fmt(buf, sizeof(buf), mc_tr("count"), mc_itoa(n, num))` |
| `int32_t mc_text_n(key, n, buf, size)` | 0.22 | Text mit Mehrzahlform: sucht `KEY.<Form>` zur Zahl `n` (Form nach der OS-Tabelle), sonst `KEY.other`; siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) |

Wechselt die Sprache, beendet das OS die App (`MC_UI_EV_QUIT`) und startet sie neu. Eine App liest ihre Texte deshalb beim Start. Grenze: `strings.txt` höchstens 32 KiB.

## Wecker und Timer (Recht `NOTIFY`, ab 0.8)

Vier Wecker, die alle Apps teilen (die Uhr-App zeigt sie), und ein Countdown. Bei Fälligkeit klingelt das OS und zeigt einen Hinweis, auch im Ruhezustand.

`MC_ALARM_MAX` = 4, `MC_ALARM_DAILY` = `0x7F` (Tage: Bit 0 = Montag bis Bit 6 = Sonntag). `mc_alarm_t` (5 Byte): `used`, `on`, `hour`, `minute`, `days` (0 = einmalig: klingelt beim nächsten Vorkommen und schaltet sich dann selbst aus, `MC_ALARM_ONCE`; vor OS 0.34 hieß 0 „klingelt nie“). Das Schlummern (10 min) übernimmt das OS im Klingel-Hinweis und über die Gerätetaste; Apps brauchen dafür keinen Aufruf. Die Wahrheitswerte `used` und `on` liest das OS aus WebAssembly als einzelne Bytes und wertet jeden Wert ungleich 0 als wahr. Weckzeiten gelten in der lokalen Zeit samt Sommerzeit: Eine Zeit, die im Frühjahr ausfällt, wird übersprungen, und im Herbst klingelt der Wecker in beiden Vorkommen der doppelten Stunde. Das setzt eine gestellte Uhr voraus; getestet ist das nur auf dem Host.

| Funktion | Beschreibung |
| --- | --- |
| `mc_alarm_get(index, *out)` | Wecker 0 bis 3 lesen |
| `mc_alarm_set(index, *alarm)` | Wecker setzen; `used = false` löscht ihn |
| `mc_timer_start(seconds)` | Countdown von 1 s bis 24 h; ersetzt einen laufenden |
| `mc_timer_stop()` | Countdown stoppen |
| `int32_t mc_timer_left()` | verbleibende Sekunden (0, wenn keiner läuft) oder Fehler |

## Mesh: MeshCore über LoRa (ab 0.8)

Das OS betreibt einen MeshCore-Knoten, den alle Apps teilen; siehe [MeshCore](MeshCore). **Lesen** braucht `LORA_RX`, **Senden, Namen ändern, Advert, Kanäle und Kontakte vergessen** brauchen `LORA_TX`. Kontakte nennt man mit den ersten `MC_MESH_KEY_LEN` = 6 Byte ihres Schlüssels. Kanäle liegen in den Slots 0 bis `MC_MESH_CHANNELS - 1` = 3, Slot 0 ist der öffentliche Kanal.

Konstanten: `MC_MESH_TEXT_MAX` = 160 Byte je Nachricht, `MC_MESH_DIRECT` = `0xFF` (Kanal einer Direktnachricht), `MC_MESH_GONE` = `0xFE` (Nachricht eines entfernten Kanals). Zustände einer Nachricht: `MC_MESH_IN` = 0 (empfangen), `MC_MESH_SENT` = 1, `MC_MESH_DELIVERED` = 2 (Empfänger hat bestätigt), `MC_MESH_FAILED` = 3.

| Funktion | Recht | Beschreibung |
| --- | --- | --- |
| `mc_mesh_info(*out)` | `LORA_RX` | `ready`, Name und Schlüssel des Knotens, Zahl der Kontakte und Nachrichten, `newest` (laufende Nummer der neuesten Nachricht, 0 = keine; wer neue Nachrichten erkennen will, fragt das ab, z. B. sekündlich) |
| `mc_mesh_contact(index, *out)` | `LORA_RX` | Kontakt: Name, Schlüssel, Typ (1 Chat, 2 Repeater, 3 Raum, 4 Sensor), Sprünge (`0xFF` = Weg unbekannt), zuletzt gehört |
| `mc_mesh_message(index, *out)` | `LORA_RX` | Nachricht Nummer `index`, 0 = neueste (das OS hält den Verlauf, derzeit 200 Nachrichten): `seq`, Zeit, Kanal, Gegenstelle, Zustand, Text |
| `mc_mesh_channel(slot, *out)` | `LORA_RX` | Name und Schlüssel (Base64) eines Kanals; `MC_ERR_NOT_FOUND` für einen freien Slot |
| `mc_mesh_send(key, text)` | `LORA_TX` | Direktnachricht |
| `mc_mesh_send_channel(slot, text)` | `LORA_TX` | Nachricht in einen Kanal |
| `mc_mesh_advert()` | `LORA_TX` | den Knoten allen in Reichweite bekannt machen |
| `mc_mesh_set_name(name)` | `LORA_TX` | Namen des Knotens ändern |
| `mc_mesh_contact_remove(key)` | `LORA_TX` | Kontakt vergessen (er kommt mit seinem nächsten Advert wieder) |
| `mc_mesh_channel_add(name, psk, *slot)` | `LORA_TX` | Kanal anlegen: mit Base64-Schlüssel `psk`; ohne (`""`) legt `#name` den Hashtag-Kanal an, den jede MeshCore-App unter diesem Namen findet, jeder andere Name einen privaten Kanal mit Zufallsschlüssel; ein Kanal mit demselben Schlüssel liefert seinen Slot; `MC_ERR_FULL`, wenn alle Slots belegt sind; `slot` darf NULL sein |
| `mc_mesh_channel_remove(slot)` | `LORA_TX` | Kanal entfernen (nicht Slot 0) |

Strukturgrößen (ABI): `mc_mesh_info_t` 52 Byte, `mc_mesh_contact_t` 44, `mc_mesh_message_t` 212, `mc_mesh_channel_t` 80.

Die weitergehenden Mesh-Funktionen aus Gate-ABI 0.9 bis 0.11 gibt es seit Gate-ABI 0.21 (SDK 0.15.0) auch für WebAssembly, insgesamt 31 Importe mit Strukturen und `_Static_assert` im Header: Nachrichtendetails (`mc_mesh_message_ex`, `_mark_read`, `_message_delete`, `_chat_clear`, `_resend`), Kontaktdetails und -flags (`_contact_info`, `_contact_set_flags`, `_contact_add`, `_reset_path`, `_set_path`, `_self_pub`), Kanäle (`_channel_rename`, `_channel_prefs` und `_channel_set_prefs` mit Bereich), Blockieren (`_block`, `_blocked`), Einstellungen des Knotens (`_prefs`, `_set_prefs`, `_advert_local`), Ping und Trace (`_ping`, `_trace`, `_probe`), Anmelden und Abfragen bei Repeatern und Räumen (`_login`, `_logout`, `_session`, `_request`, `_remote`, `_command`; Abfragearten unter anderem Status, Telemetrie, Regionen, Zugriffsliste, Nachbarn) sowie `_export` und `_import`. Rechte wie bei den C-Funktionen (`LORA_RX` zum Lesen, `LORA_TX` für alles andere; Export und Import brauchen zusätzlich `SD`). Dazu kommt `mc_time_from_epoch(epoch, *out)`, das einen Unix-Zeitstempel in Ortszeit wandelt. `os_min` ist `"0.21"`.

## Funkeinstellungen (ab 0.8, frei)

`mc_radio_get(*out)` liest die Funkeinstellungen (`mc_radio_t`, 24 Byte, Größe unverändert): `freq_khz` (z. B. 869618), `bw_x10` (Bandbreite in 0,1 kHz, z. B. 625), `sf` (7 bis 12), `cr` (5 bis 8 für 4/5 bis 4/8), `tx_dbm`, `ready`, `managed` (ab 0.18: der Funk gehört gerade der Meshtastic-App, `radio_set` schlägt dann fehl), die Zahl der empfangenen und gesendeten Pakete seit dem Start, RSSI und SNR des letzten Pakets. Ändern dürfen die Einstellungen nur Apps mit `SYSTEM`, und das nur in C (`radio_set` ist kein WebAssembly-Import).

## Einstellungen und Store als WebAssembly (ab Gate-ABI 0.22)

Mit Gate-ABI 0.22 (SDK 0.16.0, `os_min` `"0.22"`) lassen sich Einstellungs- und Store-Apps als WebAssembly schreiben. Neue Importe (zusätzlich zu `mc_time_set`, `mc_text_n` und `mc_fs_usage` oben):

| Gruppe | Importe | Recht |
| --- | --- | --- |
| Energie | `mc_power_set_idle`, `mc_power_sleep`, `mc_power_off` | `SYSTEM` |
| Funk | `mc_radio_set` | `SYSTEM` |
| Entwicklermodus | `mc_devmode_get`, `mc_devmode_set` | `SYSTEM` |
| Store | `mc_store_load`, `mc_store_entry`, `mc_store_installed`, `mc_store_install`, `mc_store_remove`, `mc_store_rollback` | `INSTALL` |
| Sprache | `mc_lang_info` (frei), `mc_lang_set` | `SYSTEM` zum Setzen |
| Tastatur | `mc_kbd_info` (frei), `mc_kbd_set_active` | `SYSTEM` zum Setzen |
| Anzeige | `mc_display_info` (frei), `mc_display_set_mode`, `mc_display_set_crisp` | `SYSTEM` zum Setzen |

Strukturgrößen (ABI, mit `_Static_assert` im Header): `mc_store_entry_t` 412 Byte, `mc_store_info_t` 48, `mc_lang_t` 40, `mc_kbd_t` 50, `mc_display_t` 20, `mc_fs_usage_t` 8.

## Netz, Katalog und OS-Update (ab Gate-ABI 0.23)

Ab Mosscode 0.38 (Gate-ABI 0.23, SDK 0.17, `os_min` `"0.23"`); Überblick unter [Netz-und-Updates](Netz-und-Updates).

| Import | Recht | Beschreibung |
| --- | --- | --- |
| `mc_net_get(url, buf, size)` | `NET` | lädt eine `https://`- oder `http://`-Adresse in den Speicher der App und liefert die Länge; blockiert bis zum Ende. `MC_ERR_INVALID_STATE` ohne Verbindung, `MC_ERR_FULL` wenn die Datei zu groß ist, `MC_ERR_NOT_FOUND` bei 404 |
| `mc_net_info(*out)` | frei | Zustand, gespeichertes Netz, IP, Signal, ob die Zeit von NTP kam (`mc_net_t`) |
| `mc_net_set_enabled`, `mc_net_scan`, `mc_net_connect`, `mc_net_forget` | `SYSTEM` | WLAN schalten, Netze suchen (`mc_net_ap_t`), verbinden, vergessen |
| `mc_store_refresh` | `INSTALL` | Katalog aus dem Netz laden (nur ein korrekt signierter, nicht älterer Katalog ersetzt den auf der Karte) |
| `mc_ota_*` (Info, Suchen, Installieren, Neustart) | `SYSTEM` | OS-Update, siehe [Netz-und-Updates](Netz-und-Updates); Struktur `mc_ota_t` |

Strukturgrößen (ABI): `mc_net_t` 56 Byte, `mc_net_ap_t` 36, `mc_ota_t` 48.

Lebenszyklus (ab Mosscode 0.38): Apps ohne `BACKGROUND` bekommen beim Verlassen `MC_UI_EV_BACKGROUND` (Gelegenheit zum Speichern) und werden pausiert; ihr nächstes `mc_ui_next_event` wartet ohne Zeitlimit, bis sie wieder geöffnet werden (`MC_UI_EV_FOREGROUND`) oder enden (`MC_UI_EV_QUIT`). Wer beim Verlassen speichern will, reagiert auf `BACKGROUND`, nicht auf `QUIT`.

## NFC (Recht `NFC`, ab 0.19)

Das Gerät liest und beschreibt NFC-Karten und kann selbst eine Karte sein (eine NTAG215, die ein Telefon liest); siehe [NFC](NFC). `mc_nfc_scan` wartet bis zu `timeout_ms` (höchstens 5000) auf eine Karte und merkt sie als aktuelle Karte der App; die anderen Aufrufe arbeiten auf ihr. Ohne Karte liefern sie `MC_ERR_INVALID_STATE`, hat sie das Feld verlassen `MC_ERR_IO`, findet `mc_nfc_scan` keine `MC_ERR_NOT_FOUND`. Die Aufrufe blockieren, solange der Leser mit der Karte spricht.

Konstanten: `MC_NFC_NDEF_MAX` = 1024 (größte Nachricht zum Lesen oder Schreiben), `MC_NFC_EMU_MAX` = 491 (größte Nachricht der nachgeahmten Karte), `MC_NFC_BLOCK_MAX` = 32. NDEF-Nachrichten sind die reine Datensatzfolge (NFC Forum NDEF 1.0) ohne das TLV, in das die Karte sie packt; ein Link-Datensatz für `https://example.org` ist `D1 01 0C 55 04` gefolgt von `example.org` als Text. Lesen liefert die Länge oder einen Fehler (`MC_ERR_BUF_TOO_SMALL`, wenn die Nachricht größer ist).

| Funktion | Beschreibung |
| --- | --- |
| `mc_nfc_status(*out)` | `ready` (das Gerät hat NFC), Zustand der Emulation (0 aus, 1 wartet auf einen Leser, 2 wird gelesen), ob die eigene App nachahmt, Zahl der Leser seit dem Start |
| `mc_nfc_scan(timeout_ms, *tag)` | sucht eine Karte; `mc_nfc_tag_t`: Technik, Familie, UID, SAK/ATQA, Blockgröße und -zahl, Nutzerspeicher, Name („NTAG215“, „MIFARE Classic 1K“ …) |
| `int32_t mc_nfc_ndef_read(buf, size)` | NDEF-Nachricht der Karte lesen |
| `mc_nfc_ndef_write(msg, len)` | NDEF-Nachricht auf die Karte schreiben (eine leere NTAG wird formatiert) |
| `int32_t mc_nfc_block_read(block, *key, buf, size)` | einen Block lesen (4 Byte bei NTAG/Ultralight und den meisten ISO-15693-Karten, 16 bei MIFARE Classic); `key` = `NULL` heißt Schlüssel A `FF FF FF FF FF FF`, ein falscher Schlüssel gibt `MC_ERR_DENIED` |
| `mc_nfc_block_write(block, *key, data, len)` | einen Block schreiben; Blöcke, die die Karte sperren oder zerstören könnten (UID, Lock- und Konfigurationsseiten, Sector Trailer), lehnt das OS mit `MC_ERR_INVALID_ARG` ab |
| `mc_nfc_emulate(ndef, len)` | das Gerät als NTAG215 nachahmen lassen; solange das läuft, kann niemand Karten lesen |
| `mc_nfc_emulate_stop()` | Nachahmung beenden (sonst endet sie mit der App) |

Strukturgrößen (ABI): `mc_nfc_tag_t` 48 Byte, `mc_nfc_key_t` 8, `mc_nfc_status_t` 8.

## NDEF-Hilfen (ab SDK 0.13.0, frei)

`#include "mosscode_ndef.h"` bringt NDEF-Hilfen für WebAssembly-Apps. Der Code liegt in `lib/mosscode_ndef.c`, `build-app.sh` baut ihn in jede App, der Linker entfernt Ungenutztes. Es ist kein Recht und kein OS-Aufruf nötig; die Namen entsprechen der OS-Bibliothek `mc_ndef`. Zusammen mit den NFC-Aufrufen siehe [NFC](NFC).

| Funktion | Beschreibung |
| --- | --- |
| `mc_ndef_next`, `mc_ndef_count` | Datensätze einer Nachricht durchlaufen und zählen |
| `mc_ndef_kind` | Art eines Datensatzes: `MC_NDEF_TEXT`, `_URI`, `_VCARD`, `_MIME`, `_EMPTY`, `_OTHER` |
| `mc_ndef_text`, `mc_ndef_uri` | Text oder Link lesen |
| `mc_ndef_vcard_get(rec, "FN"/"TEL"/"EMAIL", out, size)` | ein Feld einer vCard lesen |
| `mc_ndef_writer_init` | eine Nachricht zum Bauen beginnen |
| `mc_ndef_add_text`, `mc_ndef_add_uri` | Text- oder Link-Datensatz anhängen |
| `mc_ndef_add_vcard(w, name, phone, mail)` | Kontakt als vCard 3.0 anhängen |
| `mc_ndef_add_mime`, `mc_ndef_add` | MIME-Datensatz oder rohen Datensatz anhängen |

`tools/test.sh` im SDK testet sie auf dem Host (mit ASan/UBSan) und als WebAssembly-Build.

## Rust (ab SDK 0.17)

Das SDK bringt die Crate `rust/mosscode` (`no_std`, ohne Allokator) mit: alle Importe roh als `mosscode::sys` (aus `mosscode.h` mit `rust/gen_sys.py` erzeugt) und eine sichere Schicht (`ui::add`, `set_text`, `set_value`, `next_event`, `log`, `notify`, `kv_get`/`kv_set`, `local_time`, `text`/`text_n`, `format` mit Platzhaltern, `Text<N>` als fester Puffer). Das Makro `mosscode::app!(main)` legt den Einstieg an, eine Panik ist ein Trap. Siehe [App-Entwicklung](App-Entwicklung#rust-ab-sdk-017).

## Hilfsfunktionen (ohne libc)

| Funktion | Beschreibung |
| --- | --- |
| `memcpy`, `memmove`, `memset`, `strlen` | wie in der C-Bibliothek |
| `char *mc_itoa(int32_t v, char *buf)` | schreibt die Dezimalzahl nach `buf` (mindestens 12 Byte) und liefert `buf` |
| `char *mc_strlcat(dst, src, size)` | hängt `src` an `dst` an (Größe `size`, immer NUL-terminiert), liefert `dst` |

## Nur für C-Apps (Gate-ABI 0.13 und 0.14)

Einige Gate-Funktionen sind nicht als Importe vorhanden, zum Beispiel `mc_gate_power_off` (ab 0.13, Recht `SYSTEM`; schaltet das Gerät aus und liefert `MC_ERR_INVALID_STATE`, wenn USB-Strom es am Laufen hält). Dazu gehört `mc_gate_lang_set` (ab 0.14, Recht `SYSTEM`; wechselt die Sprache). Sie stehen in `mc_gate.h` im OS-Repo und sind unter [Gate-und-Capabilities](Gate-und-Capabilities) aufgeführt.
