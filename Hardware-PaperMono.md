# Hardware PaperMono

Diese Seite beschreibt das Zielgerät (M5Stack PaperMono, C153) mit seinen Chips, Pins und Adressen, den Stand des Bring-ups und den Abgleich mit der Firmware Launcher.

> **Alle Treiber für L1 und L2 sind ungetestet.** Sie sind ohne Gerät geschrieben, aus der M5Stack-Dokumentation (PinMap, Schaltplan V0.6.2) und den MIT-Projekten `m5stack/M5PaperMono-OTP-Demo`, `m5stack/M5IOE1` und `m5stack/M5PM1`. Sie bauen ohne Warnung, liefen aber noch nie auf echter Hardware. Der Bring-up beginnt mit der Lieferung des Geräts (geplant ab 16.12.2026). Was unten als „Annahme“ steht, ist aus der Dokumentation erschlossen und muss geprüft werden.

Quelle der Pins: `components/mc_board/include/mc_board.h`; die Verdrahtung der Treiber mit den Diensten steht in `main/board_papermono.c` ([mc_board.h](https://github.com/mosscode-os/mosscode/blob/main/components/mc_board/include/mc_board.h), [board_papermono.c](https://github.com/mosscode-os/mosscode/blob/main/main/board_papermono.c)).

## Chips

| Funktion | Chip | Treiber | Bus |
| --- | --- | --- | --- |
| Prozessor | ESP32-S3R8, 16 MB Flash, 8 MB Octal-PSRAM | ESP-IDF | |
| E-Paper | SSD1677, 3,97", 480 × 800 | `mc_drv_ssd1677` | SPI2 |
| Touch | FT6336G | `mc_drv_ft6336` | I2C 0x38, INT GPIO 4 |
| Uhr (RTC) | RX8130CE | `mc_drv_rx8130` | I2C 0x32 |
| Power-IC | M5PM1 | `mc_drv_pm1` | I2C 0x6E |
| IO-Expander | M5IOE1 | `mc_drv_ioe` | I2C 0x4F |
| LoRa | SX1262 | `mc_drv_sx1262` (RadioLib 7.8.1) | SPI3 |
| microSD | | `mc_fs` (SDMMC) | 4 Bit |
| Summer | passiver Piezo | `board_papermono.c` | GPIO 42, PWM (LEDC) |
| Lader | IP2315 | nicht angebunden | I2C 0x75, nur solange der M5IOE1 ihn verbindet |
| NFC | ST25R3916 | `mc_drv_st25r3916` (M5Unit-NFC), Dienst `mc_nfc`, siehe [NFC](NFC) | I2C 0x50, IRQ GPIO 6, Enable über M5IOE1 PYG4 |
| Lagesensor | BMI270 | kein Treiber | I2C 0x68 |

Weitere Pins ohne Nutzung im OS: PDM-Mikrofon (Daten GPIO 46, Takt GPIO 45, Strom über M5IOE1-Pin PYG12), zwei LEDs am M5IOE1 (PYG8, PYG9).

## Pins des ESP32-S3

| Funktion | GPIO |
| --- | --- |
| System-I2C (Touch, RTC, PM1, IOE, NFC, IMU, Lader): SDA / SCL | 47 / 48, 100 kHz |
| E-Paper (SPI2): MOSI / SCK / CS / DC / BUSY | 14 / 15 / 16 / 17 / 18 |
| Touch-Interrupt | 4 |
| Interrupt M5PM1 / M5IOE1 / NFC | 1 / 7 / 6 |
| M5PM1 Boot | 0 |
| LoRa (SPI3): MOSI / MISO / SCK / NSS / BUSY / IRQ (DIO1) | 38 / 40 / 39 / 41 / 21 / 5 |
| microSD (SDMMC, 4 Bit): CMD / CLK / D0 / D1 / D2 / D3 | 12 / 13 / 11 / 10 / 9 / 8 |
| Tasten A / B | 2 / 3 |
| Summer | 42 |
| PDM-Mikrofon: Daten / Takt | 46 / 45 |

## I2C-Adressen

| Adresse | Gerät |
| --- | --- |
| 0x38 | FT6336G (Touch) |
| 0x32 | RX8130CE (RTC) |
| 0x6E | M5PM1 (Power) |
| 0x4F | M5IOE1 (IO-Expander) |
| 0x75 | IP2315 (Lader) |
| 0x50 | ST25R3916 (NFC) |
| 0x68 | BMI270 (IMU) |

Das System-I2C gehört dem Board (`mc_board`); nur dort erzeugt `i2c_new_master_bus` den Bus (Owner-Regel, siehe [Architektur](Architektur)).

## M5IOE1 (IO-Expander)

Der Pin-Index ist PYG*n* − 1. Die Pins schalten die Versorgung und die Resets der anderen Bausteine:

| Pin | Index | Funktion |
| --- | --- | --- |
| PYG1 | 0 | `TF_DET`: microSD eingesteckt (low) |
| PYG2 | 1 | `LORA_ANT_SW`: Antennenschalter (Pegel Annahme) |
| PYG3 | 2 | `EPD_PWR`: E-Paper 3,3 V |
| PYG5 | 4 | `EPD_RST`: E-Paper-Reset |
| PYG6 | 5 | `TP_RST`: Touch-Reset |
| PYG8 | 7 | LED grün |
| PYG9 | 8 | LED blau |
| PYG10 | 9 | `LORA_RST`: LoRa-Reset |
| PYG11 | 10 | verbindet den Lader mit dem I2C, kurz halten |
| PYG12 | 11 | Mikrofon-Strom |
| PYG13 | 12 | `TP_PWR`: Touch-Strom |
| PYG14 | 13 | `TF_PWR`: microSD-Strom |

## M5PM1 (Power-IC)

| GPIO | Funktion |
| --- | --- |
| 0 | RTC-Interrupt |
| 2 | `LORA_EN`: schaltet das LoRa-Modul ein |
| 3 | Frontlicht (PWM 0, 5 kHz, Gamma 2) |
| 4 | IMU-Interrupt |

Der M5PM1 liefert außerdem die Akkuspannung, die Stromquelle (USB, 5VIN) und schaltet das Gerät ab. Beim Start hält das OS den 3,3-V-LDO, schaltet den Watchdog ab, Laden und DC-DC/LDO an und den I2C-Schlaf aus (auch beim M5IOE1). Siehe [Energie](Energie).

## Abgleich mit der Firmware Launcher

Die Firmware [Launcher](https://github.com/bmorcelli/Launcher) (MIT) läuft auf dem PaperMono (ab Version 2.9; Darstellung und Touch sind dort auf dem Gerät behoben). Mosscode hat seine Annahmen damit abgeglichen:

| Stimmt überein | |
| --- | --- |
| Pins | alle in der Tabelle oben |
| M5IOE1-Belegung | E-Paper-Strom und -Reset, Touch-Strom und -Reset, SD-Strom |
| microSD | 4 Bit |
| Touch | I2C 0x38, GPIO 4 |
| Tasten | GPIO 2 und 3 |
| SSD1677-Register | Booster, Gate-Zeilen, Rand; `0x22` = `0xF7` voll bzw. `0xFF` teilweise |

**Übernommen** hat Mosscode aus dem Abgleich (OS 0.25.0): M5IOE1-I2C-Schlaf aus, M5PM1-Watchdog aus, LDO-Haltung an, Laden/DC-DC/LDO an, „lädt“ über die Stromquelle (USB), Frontlicht mit 5 kHz und Gamma 2, Ausschalten über den M5PM1. Aus dem Panel-Treiber der Firmware (DisplayDrivers, GPL-3.0, von GxEPD2 abgeleitet) ist ab OS 0.26.0 der **Teil-Refresh im Fenster samt Abgleich von RAM 2** übernommen; seitdem steht das OS unter GPL-3.0 (siehe [Lizenzen](Lizenzen) und [Display-und-E-Paper](Display-und-E-Paper)).

Die Touch-Achsen (`TOUCH_SWAP_XY`, `TOUCH_MIRROR_X`, `TOUCH_MIRROR_Y`) lassen sich in `board_papermono.c` umschalten; die Tabelle der Launcher-Firmware steht dort als Kommentar (sein Hochformat nimmt die Rohwerte unverändert).

## Gerätetest und Gerätescript

Für den Bring-up gibt es die eingebaute App „Gerätetest“ (siehe [Apps](Apps#gerätetest)): Sie prüft Uhr, Akku, SD-Karte und Funk auf einmal sowie Bildschirm, Schlieren nach Teil-Refreshs, Touch, NFC (Karte an die Rückseite), Frontlicht und Summer Schritt für Schritt. Beim Touch nennt sie gespiegelte oder vertauschte Achsen samt den Konstanten in `mc_board`. Ihr „Akku-Protokoll“ schreibt jede Minute Laufzeit, Spannung, Prozent und Laden in `akku.csv` (Datenordner der App, letzte 240 Zeilen) und läuft im Hintergrund weiter, etwa für Strommessungen. Flashen, Log und Coredump übernimmt `tools/device.sh`, siehe [Erste-Schritte](Erste-Schritte#firmware-bauen-und-flashen).

## Abgleich mit M5Stacks Firmware

Die Treiber sind mit M5Stacks eigener Firmware [M5PaperMono-UserDemo](https://github.com/m5stack/M5PaperMono-UserDemo) (MIT, läuft auf echter Hardware) und dem Schaltplan V0.6.2 abgeglichen. Pins, I2C-Adressen, die Belegung des M5IOE1, Ausrichtung und Touch stimmen. Mosscode 0.38.1 übernimmt daraus die Einstellungen des LoRa-Moduls (TCXO 3,0 V, LDO, 140 mA), Wartezeiten und Wiederholungen beim Start von M5PM1, M5IOE1, microSD und NFC, das Löschen alter Weck- und IRQ-Einstellungen im M5PM1 und im RX8130 sowie den Boot-Schutz. Offene Fragen zur Anzeige (Adressierung im Graumodus, Booster, SPI-Takt, eigene LUTs) stehen in `docs/bringup.md`, Abschnitt „Abgleich mit M5Stacks eigener Firmware“.

## Aus der Doku erschlossen, unbedingt prüfen

| Was | Annahme | Quelle |
| --- | --- | --- |
| M5IOE1-Pins | Index = PYGn − 1; alle Zuordnungen stimmen mit dem Schaltplan V0.6.2 überein, PYG7 ist frei | Schaltplan V0.6.2 (geprüft) |
| TP_RST, TP_PWR, TF_EN, TF_DET, LORA_RST, LORA_ANT_SW | PYG6, PYG13, PYG14, PYG1, PYG10, PYG2; `TF_DET` über den internen Pull-up des M5IOE1 | Schaltplan V0.6.2 (geprüft) |
| Grau-Modus | RAM X läuft im Graumodus rückwärts | Kommentar im M5-Beispiel |
| M5PM1-Schlafmodus | I2C-Schlaf abgeschaltet (Register 0x09) | M5PM1-Bibliothek |
| IP2315 (Lader) | nicht dauerhaft am Bus lassen, PYG11 bleibt aus | M5Stack-Doku |
| Aufwecken aus Light Sleep | FT6336-INT (GPIO 4) und Tasten (GPIO 2, 3) sind low-aktiv mit internen Pull-ups; der Touch-Controller meldet im Ruhezustand eine Berührung per INT | Schaltplan, FT6336-Datenblatt (Modus „Monitor“) |
| Ladezustand | Lader nicht angebunden; „lädt“ = am USB mit eingeschaltetem Laden, auch bei vollem Akku | M5PM1-Bibliothek, Launcher |
| Panel-Reset | 10 ms low, 10 ms high (Launcher 8 ms/2 ms; GxEPD2 nennt 10 ms) | GxEPD2, Launcher |
| Summer | passiver Piezo an GPIO 42, per PWM (LEDC), 2,7 kHz, 50 % | Pinout |
| SX1262-TCXO, Regler, Strom | 3,0 V an DIO3, LDO, Strombegrenzung 140 mA (ab Mosscode 0.38.1) | M5Stacks Firmware `M5PaperMono-UserDemo` (`hal_lora.cpp`) |
| SX1262-Antennenpfad | DIO2 schaltet TX/RX, M5IOE1 PYG2 (`SX_ANT_SW`) dauerhaft high | `M5PaperMono-UserDemo`, Schaltplan V0.6.2 |
| SX1262-Strom | M5PM1-GPIO 2 (`LORA_EN`) high schaltet das Modul ein | PinMap |
| PSRAM | Octal-Modus; `SPIRAM_IGNORE_NOTFOUND` ist an | noch nicht auf Hardware geprüft |

## Bring-up-Checkliste (Welle 1)

Die Liste in der Reihenfolge abarbeiten; jeder Schritt baut auf dem vorigen auf. Die vollständige Fassung steht in [docs/bringup.md](https://github.com/mosscode-os/mosscode/blob/main/docs/bringup.md); sie enthält auch einen Tagesplan ab dem 16.12. (nach Risiko geordnet: zuerst die Anzeige und das Namensschild für den 40C3, Funk und NFC danach, ein Puffer am Ende) und eine Liste, was vorher bereitzulegen ist.

**Vorher:** MeshCore-Identität sichern (Export), Werksfirmware merken (<https://burner.m5stack.com/firmware/2089640807996628993/>, Factory Reset), den ganzen Flash sichern (`tools/device.sh backup PORT`, zurück mit `restore`), dann `tools/device.sh run PORT` (oder `idf.py -p PORT flash monitor`); den Gerätetest ab Schritt 3 mitlaufen lassen.

| Schritt | Prüfen |
| --- | --- |
| 1. Start und Speicher | Log `Mosscode 0.x`, kein Absturz; PSRAM (8 MB Octal) erkannt, sonst `CONFIG_SPIRAM_MODE_OCT` prüfen |
| 2. I2C-Bus (100 kHz) | `M5IOE1 firmware …` und `M5PM1 firmware …` im Log; Gerät bleibt nach dem Loslassen der Ein-Taste an (LDO-Haltung) und startet nicht nach einiger Zeit neu (Watchdog aus); nach Minuten antworten M5PM1 und M5IOE1 noch; `touch chip id …` (0x38); RTC antwortet (0x32) |
| 3. E-Paper | Panel wird weiß ohne „BUSY timeout“; Startbildschirm erscheint mit Statusleiste oben; **Ausrichtung prüfen** (sonst `flip_x`/`flip_y`); Voll-Refresh zeigt 4 Graustufen in gleicher Lage wie die Teilaktualisierung (sonst `gray_flip_y`); Teilaktualisierung flackert nicht, Grau als Punktraster; Teil-Refresh im Fenster ändert nur den richtigen Ausschnitt und zieht RAM 2 nach (zum Vergleich `partial_window = false` oder Refresh-Art „Ganz“); Zeiten messen: Teil unter 0,5 s, Voll unter 3 s; Gerätetest „Schlieren“: Feld nach 10 Teil-Refreshs sauber, sonst `MC_DISPLAY_PARTIAL_LIMIT` senken |
| 4. Touch | ein Tipp auf eine Kachel öffnet die richtige App (sonst `TOUCH_SWAP_XY`/`TOUCH_MIRROR_*`); Ränder: aktive Fläche x 5 bis 475, y 5 bis 795 |
| 5. Frontlicht | Regler ändert die Helligkeit; kein Pfeifen oder Flackern bei 5 kHz; Gamma 2 wirkt gleichmäßig |
| 6. Uhr | Zeit stellen (ab Mosscode 0.37 in Einstellungen → Datum und Uhrzeit), aus- und einschalten: Zeit bleibt; Wochentag stimmt (die RTC zählt ab Sonntag, das OS ab Montag) |
| 7. microSD | (ab Mosscode 0.37 auch Karte im Betrieb ziehen und stecken, Kartenschalter TF_DET) FAT32-Karte: Log `microSD …, … MiB`; Inhalt von `dist/` des Katalogs nach `/store/` kopieren: der Store zeigt den Katalog, der Zähler lässt sich installieren und starten |
| 8. Ruhezustand und Akku | Statusleiste zeigt den Akku (gegen eine Messung am Netzteil vergleichen); am USB „lädt“, am Akku nicht; „Ausschalten“ schaltet am Akku aus, die Ein-Taste startet wieder, am USB bleibt es an; „Jetzt in den Ruhezustand“ zeigt den Ruhebildschirm, das Licht geht aus; Antippen und beide Tasten wecken, der Tipp löst nichts aus; Stromaufnahme messen; nach 2 Minuten ohne Berührung schläft das Gerät von selbst ein |
| 9. Wecker und Summer | Timer 1 min, Gerät in den Ruhezustand: nach einer Minute wacht es auf, Hinweis erscheint, der Summer piept im 0,4-s-Takt; Antippen beendet, sonst nach 60 s; Lautstärke und Ton prüfen (2,7 kHz); Schlummern per Schaltfläche und per Gerätetaste (auch aus dem Ruhezustand; die Taste darf das Gerät nicht schlafen legen), nach 10 min klingelt es erneut; Wecker mit Wochentagen und einmalig |
| 10. LoRa und MeshCore | Log `sx1262: 869.618 MHz, BW 62.5 kHz, SF8 …` mit der TCXO-Spannung („trying without“: kein TCXO oder andere Spannung, 1,8 V probieren; `begin: -2`: LORA_EN, Reset, NSS 41, BUSY 21 prüfen); „Bekannt machen“ wird vom MeshCore-Gerät in der Nähe gesehen; Advert kommt an; Direktnachricht hin und zurück mit Status „zugestellt“; öffentlicher Kanal in beide Richtungen; Reichweite (sonst Antennenschalter und DIO2); Funkeinstellungen wirken ohne Neustart; Hashtag-Kanal mit der MeshCore-App; Neustart behält Name, Schlüssel, Kontakte, Kanäle; Stromaufnahme im Empfang messen |
| 11. NFC | Log `st25r3916: ready (IRQ 6)` (sonst „not found at 0x50“: Enable/Reset über M5IOE1 PYG4 und I2C-Scan prüfen); Gerätetest: NTAG an die Rückseite, Typ und UID erscheinen, Reichweite notieren; App „NFC“: NTAG mit NDEF, MIFARE Classic, ISO 15693 lesen; Text, Link und Kontakt auf eine NTAG215 schreiben; Karte nachahmen mit Android und iPhone, danach wieder lesen; Stromaufnahme (Suchen, Emulation) messen, siehe [NFC](NFC) |

**Boot-Schutz (ab 0.38.1):** Stürzt microSD, Touch, LoRa oder NFC beim Start ab oder hängt länger als 15 s, startet das Gerät neu und lässt diesen Teil weg (Log: `… crashed or hung while starting: off until the device is switched off`). Aus- und wieder Einschalten versucht ihn erneut. Anzeige und Namensschild laufen so auch dann, wenn Funk oder NFC noch nicht gehen.

**Wenn etwas schiefgeht:** Anzeige fehlerhaft → Einstellungen → „Aktualisieren“ → „Ganz“ oder „Nur voll“ (ohne neu zu flashen); Abstürze beim Start → nach 2 in 3 Starts abgesicherter Modus, `tools/device.sh coredump`; Bootschleife → trotzdem flashbar über den USB-Seriell/JTAG-Port (sonst Download-Modus von Hand: Ein-Taste halten, bis die rote LED blinkt); zurück zur Werksfirmware mit `tools/device.sh restore` oder M5Burner; zum Vergleich Launcher (<https://github.com/bmorcelli/Launcher>). Einzelheiten in `docs/bringup.md`.

Danach folgen die Fragen, die erst Messungen beantworten: Speicherquoten, Akku-Strategie, ob MeshCore im Ruhezustand weiterläuft. Siehe [Roadmap-und-Status](Roadmap-und-Status).
