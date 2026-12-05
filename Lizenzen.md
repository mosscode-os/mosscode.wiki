# Lizenzen

Diese Seite nennt die Lizenzen aller Teile von Mosscode: das OS, die Zusatzerlaubnis für WebAssembly-Apps, SDK, Apps und Katalog, den Fremdcode, die Schriften und die Assets des Namensschilds.

## Überblick

| Teil | Lizenz |
| --- | --- |
| OS ([mosscode](https://github.com/mosscode-os/mosscode)) ab Version 0.26.0 | **GPL-3.0-or-later**, mit Zusatzerlaubnis für WebAssembly-Apps |
| OS bis Version 0.25.x | MIT (bleibt unter MIT nutzbar) |
| SDK ([sdk](https://github.com/mosscode-os/sdk)) | MIT |
| Store-Apps (Repos `counter`, `reader`, `radiolog`, `40c3-namebadge`) | MIT (Code) |
| Eingebaute MeshCore-App ([meshcore-app](https://github.com/mosscode-os/meshcore-app)) | MIT |
| Eingebaute Meshtastic-App ([meshtastic-app](https://github.com/mosscode-os/meshtastic-app)) | MIT |
| Katalog-Werkzeuge ([spores](https://github.com/mosscode-os/spores)) | MIT; jede App im Katalog hat die Lizenz ihres Quell-Repos |
| Fremdcode | behält seine Lizenz und seinen Copyright-Hinweis, siehe unten |

Der Lizenztext steht in der Datei `LICENSE` jedes Repos.

## OS: GPL-3.0-or-later ab 0.26.0

Ab Version 0.26.0 steht das OS unter der **GNU General Public License Version 3 oder später**. Versionen bis 0.25.x sind unter der MIT-Lizenz erschienen und bleiben unter MIT nutzbar.

**Grund:** Der E-Paper-Treiber (`components/mc_drv_ssd1677`) übernimmt Teile von [GxEPD2](https://github.com/ZinggJM/GxEPD2) (Jean-Marc Zingg, GPL-3.0) in der PaperMono-Fassung, die die Firmware [Launcher](https://github.com/bmorcelli/Launcher) nutzt (deren Panel-Treiber „DisplayDrivers“ ist von GxEPD2 abgeleitet und steht unter GPL-3.0). Konkret geht es um den Teil-Refresh im Fenster samt Abgleich von RAM 2, siehe [Display-und-E-Paper](Display-und-E-Paper). Die Quelldatei trägt `SPDX-License-Identifier: GPL-3.0-or-later`.

Die eingebauten C-Apps sind Teil der Firmware. Die MeshCore- und die Meshtastic-App stehen unter MIT und dürfen so in die GPL-Firmware.

## Zusatzerlaubnis für WebAssembly-Apps

Damit Apps jede Lizenz haben dürfen, enthält das OS eine **Zusatzerlaubnis nach Abschnitt 7 der GPL** (Datei [`LICENSE-EXCEPTION`](https://github.com/mosscode-os/mosscode/blob/main/LICENSE-EXCEPTION)). Sinngemäß:

- Du darfst WebAssembly-Apps („Sporen“) schreiben, bauen, ausführen und verteilen, die Mosscode **nur über die Funktionen nutzen, die eine solche App vom Host importiert** (wie im Header `mosscode.h` des SDK deklariert), und zwar unter Bedingungen deiner Wahl.
- Eine solche App und ihr Paket fallen nicht unter die GPL, nur weil sie diese Schnittstelle nutzen oder auf Mosscode laufen.
- Die Erlaubnis gilt **nicht** für Änderungen an Mosscode selbst, daraus kopierten Code oder Apps, die in die Firmware eingebaut sind; diese bleiben unter der GPL.
- Du darfst die Erlaubnis aus Kopien entfernen, die du verteilst.

Maßgeblich ist der Wortlaut in `LICENSE-EXCEPTION`. Für Apps heißt das: Eine Store-App darf proprietär sein oder unter einer beliebigen freien Lizenz stehen; die Beispiel-Apps des Projekts sind MIT.

## SDK, Apps und Katalog

Das SDK (`mosscode.h`, Laufzeit, Werkzeug-Skripte) steht unter **MIT**, damit seine Header in Apps jeder Lizenz einfließen können. Alle Apps des Projekts (Zähler, Leser, Funkbuch, 40C3_Namebadge) sind MIT; ebenso das Repo `spores` mit seinen Werkzeugen. Eine App im Katalog hat die Lizenz ihres eigenen Repos.

## Fremdcode

Fremder Code behält seine Lizenz und seinen Copyright-Hinweis. Er liegt als Git-Submodul in `third_party/`:

| Code | Lizenz | Anmerkung |
| --- | --- | --- |
| LVGL 9.6 | MIT | Copyright LVGL Kft; auch der QR-Code-Generator (qrcodegen) |
| MeshCore (companion-v1.18.0) | MIT | Copyright Scott Powell / rippleradios.com |
| RadioLib 7.8.1 | MIT | LoRa-Funk des SX1262 |
| Crypto (rweather, „arduinolibs“) | MIT | Copyright Southern Storm Software |
| base64 | MIT | Copyright Densaugeo |
| WAMR 2.4.6 (WebAssembly Micro Runtime) | Apache-2.0 | mit GPL-3.0 verträglich |
| FreeInkBook (aus freeink-sdk-mono) | MIT, mit expat (MIT), miniz (MIT), libunibreak (zlib), pngle (MIT), TJpgDec, stb_truetype (MIT/Public Domain), Trennmuster Deutsch und Englisch aus hyph-utf8 (MIT bzw. frei) | Engine des Lesers (`third_party/freeinkbook`) |
| Monocypher 4.0.2 | BSD-2-Clause oder CC0 (nach Wahl) | Ed25519 im OS (SHA-256 ist in `mc_crypto` selbst geschrieben) |
| GxEPD2 (Jean-Marc Zingg) in der Launcher-Fassung | GPL-3.0 | Teil-Refresh im Fenster, siehe oben |
| M5Stack: `M5PaperMono-OTP-Demo`, `M5PaperMono-UserDemo`, `M5IOE1`, `M5PM1`, M5Unified | MIT | Registerangaben, Wartezeiten und Abläufe der Treiber (Copyright M5Stack) |
| LovyanGFX (in M5GFX), Look-up-Tabellen des SSD1677 | FreeBSD (BSD-2-Clause), Copyright (c) 2020 lovyan03 | wahlweise Wellenform des Voll-Refreshs (`components/mc_drv_ssd1677/src/mc_ssd1677_lut.h`, Lizenztext dort) |
| LittleFS (`joltwallet/littlefs` 1.23.4, ESP-IDF-Komponente) | MIT | Flash-Volume `/flash` (`mc_fs`), nur im Gerät-Build |
| M5Unit-NFC mit M5UnitUnified, M5Utility, M5HAL (M5Stack) | MIT | Treiber des NFC-Chips ST25R3916, als Submodule; ST RFAL wird wegen seiner Lizenz bewusst nicht genutzt, siehe [NFC](NFC) |
| Firmware Launcher | MIT | Abgleich der Pins und Abläufe (der Panel-Treiber darin: GPL-3.0) |

Das OS bringt außerdem ESP-IDF und FreeRTOS mit (die Lizenzen stehen beim ESP-IDF).

## Schriften

Die Schriften in `components/mc_fonts` sind aus freien Quellschriften erzeugt und eingecheckt. Quellen und Lizenzen stehen in `tools/fonts/src/README.md`.

| Schrift | Quelle | Lizenz |
| --- | --- | --- |
| IBM Plex Sans Medium, IBM Plex Mono Medium, IBM Plex Serif (zugeschnitten als „Mosscode Book“) | IBM Corp., Copyright 2017, [github.com/IBM/plex](https://github.com/IBM/plex) | SIL Open Font License 1.1, reservierter Name „Plex“ |
| Font Awesome 5 Free (Symbole, wie LVGL v8.3.11 sie nutzt) | [fontawesome.com](https://fontawesome.com) | SIL Open Font License 1.1 (Schriften) |

Die umgewandelten Teilmengen (Bitmaps für LVGL) bleiben unter denselben Lizenzen. Weil „Plex“ ein **reservierter Schriftname** ist, heißen die umgewandelten Schriften `mc_font_*`, nicht Plex.

Die Moos-Grafiken (Uhrkarte, Ruhebildschirm, Widget „moos“) erzeugt das Skript `tools/art/gen_art.py` im Projekt selbst.

## Assets des Namensschilds

Das Namensschild [40C3-Namebadge](40C3-Namebadge) bringt Dateien mit eigenen Lizenzen mit. Die Hinweise stecken in `assets/NOTICE.txt` und `assets/LICENSE-*.txt` und damit auch im Paket:

| Teil | Lizenz |
| --- | --- |
| Citizen-Teile und 40C3-Logo (40C3-Designteam) | CC0 1.0 |
| Positionen der Teile (inoffizieller Citizen Creator von sebastian-tschen) | CC0 |
| Jersey 10 ([scfried/soft-type-jersey](https://github.com/scfried/soft-type-jersey)) | SIL Open Font License 1.1 |
| Hack ([source-foundry/Hack](https://github.com/source-foundry/Hack)) | MIT und Bitstream Vera License |
| Code der App | MIT |

## Hinweis

Diese Seite fasst die Lizenzlage zusammen und ersetzt nicht die Lizenztexte in den Repos.

## Lizenztext LovyanGFX (Look-up-Tabellen des SSD1677)

Die Firmware-Images von Mosscode ab 0.38.2 enthalten Look-up-Tabellen aus LovyanGFX (über M5GFX). Deren Lizenz verlangt diesen Hinweis:

```
Software License Agreement (FreeBSD License)

Copyright (c) 2020 lovyan03 (https://github.com/lovyan03)

All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

The views and conclusions contained in the software and documentation are those
of the authors and should not be interpreted as representing official policies,
either expressed or implied, of the FreeBSD Project.
```
