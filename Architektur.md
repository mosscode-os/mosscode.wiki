# Architektur

Mosscode hat sieben Schichten, ein einziges Tor für Apps (das Gate) und für jede Ressource genau einen Besitzer-Dienst; diese Seite beschreibt das Schichtmodell, den Boot-Ablauf und die Schichtprüfung.

![Schichtmodell: 7 Schichten, Gate in der Mitte](images/schichtmodell.svg)

*Die Grafik stammt aus dem Architekturplan und zeigt auch geplante Teile (Netz, OTA), die es noch nicht gibt.*

## Schichten

Aufrufe gehen nur nach unten. Nach oben geht es nur über Callbacks, die die höhere Schicht registriert.

| Schicht | Komponenten | Inhalt |
| --- | --- | --- |
| L6 Apps | `app_clock`, `app_hello`, `app_notes`, `app_settings`, `app_store`, `app_meshcore`, `app_meshtastic`, `app_nfc` | eingebaute C-Apps; sie binden nur `mc_gate.h`, `mc_caps.h` und `mc_base.h` ein |
| L5 Shell, WASM, Pakete | `mc_shell`, `mc_wasm`, `mc_pkg` | Apps starten und beenden, Vordergrund, Statusleiste, Startbildschirm, App-Seiten; WebAssembly-Laufzeit; Paketdienst für die SD-Karte |
| L4 Gate | `mc_gate` | Capabilities, App-Kontext, Quoten, Ops-Tabelle |
| L3 Dienste | `mc_mem`, `mc_tasks`, `mc_settings`, `mc_fs`, `mc_display`, `mc_notify`, `mc_clock`, `mc_frontlight`, `mc_power`, `mc_alarm`, `mc_kbd`, `mc_radio`, `mc_mesh`, `mc_nfc`, `mc_crash` | die Owner der Ressourcen |
| L2 Treiber | `mc_drv_ssd1677`, `mc_drv_ft6336`, `mc_drv_rx8130`, `mc_drv_ioe`, `mc_drv_pm1`, `mc_drv_sx1262`, `mc_drv_st25r3916` | E-Paper, Touch, RTC, IO-Expander, Power-IC, LoRa, NFC; nur auf dem Gerät, ungeprüft |
| L1 Board | `mc_board` | Pins und Adressen des PaperMono, System-I2C-Bus |
| L0 Plattform | `mc_base`, `mc_fonts`, `mc_crypto`, `mc_spore`, `mc_ndef`, `mc_meshcore`, ESP-IDF, LVGL, WAMR, Monocypher | Typen, Log, Sperren, JSON-Leser; Schriften; SHA-256, Ed25519, AES (CTR, CCM) und X25519; Paketformat; NDEF-Nachrichten (`mc_ndef`); MeshCore-Bibliothek |

`main/` ist der Boot (die „Composition Root“) und darf alle Schichten nutzen. `main/board_papermono.c` verbindet auf dem Gerät die Treiber mit den Diensten. Jede Komponente hat `port_esp.c` und `port_host.c`; die `CMakeLists.txt` unterscheidet per `ESP_PLATFORM`. So teilen sich Gerät und Host eine Code-Basis.

Zwei Ausnahmen vom Prinzip „nur nach unten“ sind in `layers.conf` festgelegt: Komponenten in L0 dürfen sich gegenseitig nutzen (z. B. `mc_spore` nutzt `mc_crypto`), ebenso die Dienste in L3 untereinander.

Die App-Liste (Registry der eingebauten Apps) liegt in der Shell (L5), nicht in L3: Sie braucht Manifest und App-Kontext aus dem Gate (L4).

## Owner-Regel

Jede Ressource hat genau einen Besitzer. Nur er darf die zugehörigen System-Funktionen aufrufen; alle anderen gehen über seinen Dienst.

| Symbol | Einziger Nutzer |
| --- | --- |
| `nvs_open*` | `mc_settings` |
| `heap_caps_*` | `mc_mem` |
| `xTaskCreate*` | `mc_tasks` |
| `i2c_new_master_bus` | `mc_board` |
| `fopen`, `opendir`, `mkdir`, `rmdir`, `unlink`, `rename`, `esp_vfs_fat_*` | `mc_fs` |
| `crypto_ed25519_*` | `mc_crypto` |
| `lv_init`, `lv_deinit`, `lv_display_create`, `lv_display_set_buffers*`, `lv_display_set_flush_cb`, `lv_timer_handler`, `lv_tick_set_cb`, `lv_refr_now`, `lv_indev_create` | `mc_display` |

Der Display-Dienst ist außerdem der Einzige, der Teil- und Voll-Refreshs des E-Papers auslöst. Wer LVGL-Widgets anlegt, hält dabei `mc_display_ui_lock()`.

## Dienste

| Dienst | Aufgabe |
| --- | --- |
| `mc_mem` | Speicher mit Quote je App, Freigabe beim Ende einer App |
| `mc_tasks` | Task-Buch: jeder Task mit Besitzer (App-ID oder `os`), höchstens 24 |
| `mc_settings` | Schlüssel-Wert-Speicher je Besitzer (NVS auf dem Gerät, RAM auf dem Host) |
| `mc_fs` | Dateien auf der microSD-Karte (`/sd/...`), Ordner je App |
| `mc_display` | Framebuffer, LVGL, Refresh-Planer, Refresh-Task, siehe [Display-und-E-Paper](Display-und-E-Paper) |
| `mc_notify` | die letzten 16 Mitteilungen, Zähler ungelesener |
| `mc_kbd` | Tastaturlayouts: eingebaute und aus Tastaturpaketen, aktive Auswahl, siehe [Tastaturen](Tastaturen) |
| `mc_clock` | Laufzeit und Ortszeit (Europe/Berlin) |
| `mc_frontlight` | Frontlicht an/aus, 1 bis 100 % |
| `mc_power` | Ruhezustand, Akku, Ausschalten, siehe [Energie](Energie) |
| `mc_alarm` | vier Wecker und ein Timer |
| `mc_radio` | Besitzer des LoRa-Funks, Einstellungen, Sendezeit, Statistik |
| `mc_mesh` | der MeshCore-Knoten: Identität, Kontakte, Kanäle, Nachrichten, siehe [MeshCore](MeshCore) |
| `mc_mtastic` | der Meshtastic-Knoten (C): Knoten, Kanäle, Nachrichten, Weiterleiten, PKI, siehe [Meshtastic](Meshtastic) |
| `mc_nfc` | der NFC-Dienst: Besitzer des Chips, Karten lesen und beschreiben, Karte nachahmen, siehe [NFC](NFC) |
| `mc_lang` | Sprache (Deutsch, Englisch, Sprachpakete), Texte mit Rückfall Paket → Englisch → Deutsch, siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) |
| `mc_net` | WLAN (ab Mosscode 0.38): Verbinden, gespeichertes Netz, NTP, Downloads per HTTP(S), siehe [Netz-und-Updates](Netz-und-Updates) |
| `mc_ota` | OS-Updates (ab Mosscode 0.38): signiertes `os.json`, Download in den anderen App-Slot, Rollback, siehe [Netz-und-Updates](Netz-und-Updates) |
| `mc_crash` | Absturzbuch und abgesicherter Modus |

### Abstürze und abgesicherter Modus

Das Absturzbuch zählt Boots und merkt sich je App die letzten zwei Abstürze. Eine App, die in drei Boots (der aktuelle eingeschlossen) zweimal abstürzt, läuft im abgesicherten Modus: Sie darf nicht im Hintergrund laufen. Ein WASM-Trap oder ein erzwungenes Ende zählt als Absturz. Auf dem Gerät liest der Boot den Core Dump aus und bucht den Absturz auf die App des abgestürzten Tasks (die Zuordnung auf dem Gerät ist ungeprüft).

### Apps beenden

Die Shell bittet eine App mit `MC_UI_EV_QUIT` zu enden und wartet 3 Sekunden. WebAssembly-Apps, die danach noch laufen, werden hart beendet (`mc_wasm_terminate`, auch Schleifen ohne OS-Aufruf). Eingebaute C-Apps werden nie hart beendet, weil sie Sperren halten könnten. Der Zurück-Pfeil beendet Apps ohne `BACKGROUND`; Apps mit `BACKGROUND` bekommen nur `MC_UI_EV_BACKGROUND`.

**Pausieren (ab Mosscode 0.38):** Apps ohne `BACKGROUND` werden beim Verlassen (Pille in der Statusleiste, langes Drücken auf einem Canvas) nicht mehr beendet, sondern pausiert. Sie bekommen `MC_UI_EV_BACKGROUND` (Gelegenheit zum Speichern), ihr nächstes Warten auf Ereignisse dauert dann ohne Zeitlimit, bis sie wieder geöffnet werden (`MC_UI_EV_FOREGROUND`, sie machen dort weiter, wo sie waren) oder enden (`MC_UI_EV_QUIT`). Höchstens 3 Apps sind pausiert; wird eine vierte pausiert, endet die am längsten pausierte. Der Store beendet eine pausierte App selbst, bevor er sie aktualisiert, zurücksetzt oder entfernt. Apps mit `BACKGROUND` laufen wie bisher im Hintergrund.

## Boot-Ablauf

Auf dem Gerät ruft `app_main` zuerst `mc_board_papermono_init()` (I2C-Bus, IO-Expander, Power-IC, RTC, microSD, Touch, E-Paper, Frontlicht, Summer, LoRa) und dann `mc_boot()`. Der Simulator ruft `mc_boot()` mit einem eigenen Board auf. `mc_boot()` in `main/boot.c`:

1. Uhr-Dienst starten, Version und Gate-ABI loggen.
2. Einstellungen laden, Boot zählen (Absturzbuch), die Liste entfernter optionaler Apps lesen.
3. Display-Dienst mit dem Panel starten, danach den Refresh-Task. Ohne Panel läuft das OS ohne Anzeige.
4. Frontlicht und Wecker starten.
5. Funk-Dienst starten, danach die Dienste der installierten optionalen Apps (der Mesh-Knoten für MeshCore, `mc_mtastic` für Meshtastic).
6. Power-Dienst starten.
7. Die Ops-Tabelle des Gates füllen und das Gate **versiegeln**. Danach ändert sich nichts mehr; fehlende Ops liefern `MC_ERR_NOT_SUPPORTED`.
8. Eingebaute Apps (Uhr, Hallo, Notizen, Einstellungen, Store) und installierte optionale Apps (MeshCore) bei der Shell anmelden.
9. WebAssembly-Laufzeit starten, Paketdienst mit den vertrauten Katalogschlüsseln starten und `/sd/apps` einlesen. Jede gültige App wird bei WASM-Host und Shell angemeldet.
10. Shell-Oberfläche aufbauen (Statusleiste, Startbildschirm) und einmal rendern.

Danach startet auf dem Gerät der UI-Task und die Touch-Abfrage, und der Boot bucht einen Absturz des letzten Laufs aus dem Core Dump.

Die Beispiel-Boot-Variante für den PC ist `mc_host_boot`, die ohne Fenster durchläuft.

## Optionale eingebaute Apps

MeshCore ist ab Werk installiert, lässt sich aber im Store entfernen und wieder installieren. Dasselbe gilt für Meshtastic (ab Werk nicht installiert): Es nutzt das Funkmodul alternativ zu MeshCore, die Installation der einen entfernt die andere, siehe [Meshtastic](Meshtastic). Entfernte Apps stehen in den Einstellungen (`os.boot`) und werden beim Booten weder angemeldet noch gestartet; ihr Dienst startet dann gar nicht erst.

## Schichtprüfung

Das Skript `tools/check_layers.py` prüft die Regeln aus `layers.conf`:

| Prüfung | Was |
| --- | --- |
| Quellen | jede Komponente steht in `layers.conf`; CMake-Abhängigkeiten (`REQUIRES`, `PRIV_REQUIRES`, `target_link_libraries`) zeigen nur auf erlaubte Schichten; `#include`-Zeilen nutzen nur erlaubte Header, Apps nur die Gate-Header und die C-Standardbibliothek |
| Symbole (`--libs`) | die statischen Bibliotheken des Geräte-Builds werden mit `nm` gelesen; Symbole mit Owner (siehe Tabelle oben) darf nur ihr Owner referenzieren |

Bekannte Verstöße stehen in `layers.baseline`; die Liste darf nur schrumpfen. Neue Verstöße lassen den Check scheitern, behobene müssen aus der Liste verschwinden. Der Stand: keine Verstöße. Der Check läuft in der [lokalen CI](CI-und-Tests); eigene Tests des Skripts liegen in `tools/test_check_layers.py`.

```sh
python3 tools/check_layers.py                                                           # nur die Quellen
python3 tools/check_layers.py --libs build/esp-idf --nm xtensa-esp32s3-elf-nm           # mit Symbolen
```

## Entscheidungen, die den Aufbau prägen

| Entscheidung | Grund |
| --- | --- |
| C als Sprache, C++ nur für MeshCore | ESP-IDF ist C-basiert |
| LVGL mit eigenem E-Paper-Flush | erprobt; ein Refresh-Planer statt 60 fps |
| WAMR als schneller Interpreter, kein AOT | weniger Komplexität am Anfang |
| Monocypher statt mbedTLS | mbedTLS im ESP-IDF kann kein Ed25519 |
| Eigener strenger JSON-Leser statt cJSON | keine doppelten Schlüssel, kein ungültiges UTF-8, begrenzte Tiefe; eine Quelle für Gerät und Host |
| Gate versiegelt beim Boot | nach dem Start kann niemand die Ops-Tabelle ändern |
| App-UI über IDs und Ereignis-Warteschlange | passt zu WASM, einfacher für eigene Tasks |
| Light Sleep statt Deep Sleep | Apps laufen nach dem Aufwecken ohne Neustart weiter |
| Der Mesh-Knoten läuft im OS, nicht als App | eine Identität fürs Gerät; Apps teilen ihn über das Gate |

Bei eingebauten C-Apps sind Capabilities ein Fehler- und Audit-Schutz, keine Sicherheitsgrenze: Der ESP32-S3 bietet keine sinnvolle Speicher-Isolation. Echte Isolation gibt es nur für WebAssembly-Apps.
