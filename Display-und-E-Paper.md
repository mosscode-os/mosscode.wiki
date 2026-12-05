# Display und E-Paper

Der Display-Dienst besitzt Framebuffer, LVGL und alle Refreshs des E-Papers; diese Seite beschreibt den Refresh-Planer, die vier Graustufen, das Punktraster, den SSD1677-Treiber und das Zusammenspiel mit dem Canvas.

## Aufgaben des Dienstes

`mc_display` (L3) ist der einzige Besitzer von LVGL und löst als Einziger Teil- und Voll-Refreshs aus.

- **Framebuffer:** 480 × 800 Pixel im Hochformat, 2 Bit je Pixel, 4 Pixel je Byte, der linkeste Pixel in den hohen Bits, Zeilen zu 480 Pixeln: 96 000 Byte im PSRAM.
- **LVGL:** Der Dienst startet LVGL 9.6, rendert in 8-Bit-Grau (Format L8, Teil-Rendering mit 80 Zeilen Puffer) und reduziert das Ergebnis auf vier Stufen. Wer `lv_*`-Funktionen aufruft, hält `mc_display_ui_lock()`.
- **Schriften und Sprachpakete:** Die Textschriften (IBM Plex) sind nicht mehr `const`: Ein Sprachpaket kann ihnen Ersatzschriften (`font-16.bin` bis `font-mono-48.bin`, LVGL-Binärschriften) für Zeichen jenseits von Latin-1 anhängen. Das OS lädt sie über `LV_USE_FS_MEMFS` aus dem Speicher in den PSRAM. Der LVGL-Heap ist dafür um 1 MiB größer. Die Schriftkette ist eingebaut, dann Sprachpaket, dann Tastaturpaket; so zeigt die Tastatur auch Zeichen, die die Sprache der Oberfläche nicht braucht (ein Hilfstask lädt die Schriften eines Tastaturpakets). Siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) und [Tastaturen](Tastaturen).
- **Eingabe:** `mc_display_pointer()` nimmt Touch (Gerät) oder Maus (Simulator) entgegen; jeder Druck zählt als Aktivität für den [Energie](Energie)-Dienst.
- **Panel:** Hinter dem Dienst steckt ein `mc_display_panel_t` mit einer `refresh`-Funktion: der SSD1677-Treiber auf dem Gerät, ein SDL-Fenster im [Simulator](Simulator).

## Die vier Graustufen

Das Panel kennt vier Stufen:

| Stufe | Konstante | LVGL-Wert (L8) | Farbe im Code |
| --- | --- | --- | --- |
| 0 | `MC_GRAY_BLACK` | 0x00 | `MC_COLOR_INK` |
| 1 | `MC_GRAY_DARK` | 0x55 | `MC_COLOR_DARK` |
| 2 | `MC_GRAY_LIGHT` | 0xAA | `MC_COLOR_LIGHT` |
| 3 | `MC_GRAY_WHITE` | 0xFF | `MC_COLOR_PAPER` |

`mc_display_gray_from_l8` wählt die nächste Stufe für einen 8-Bit-Wert. Echte vier Graustufen zeigt der SSD1677 **nur beim Voll-Refresh**. Beim Teil-Refresh gibt es nur Schwarz und Weiß; Grau erscheint dann als Punktraster (siehe unten).

## Refresh-Planer

Bei jedem Flush wählt der Planer eine von drei Arten:

| Art | Konstante | Was | Dauer (Ziel) |
| --- | --- | --- | --- |
| schnell | `MC_REFRESH_FAST` | Teil-Refresh, nur Schwarz/Weiß, kein Flackern, nur das geänderte Rechteck | unter 0,5 s |
| grau | `MC_REFRESH_GRAY` | Teil-Refresh mit Graustufen; nur auf Panels mit `partial_gray` | |
| voll | `MC_REFRESH_FULL` | ganzer Bildschirm mit Flackern, vier Graustufen, löscht Geisterbilder | unter 3 s (der Treiber nennt etwa 2 s) |

Die Zeitziele stammen aus der Bring-up-Checkliste und sind auf echter Hardware **ungeprüft**.

**Regeln, in dieser Reihenfolge:**

1. **Voll**, wenn es der erste Flush ist, wenn ein Voll-Refresh verlangt wird (Gate-Funktion mit Recht `EPD_REFRESH`, Einstellungen → „Bildschirm auffrischen“) oder wenn seit dem letzten Voll-Refresh schon **10** Teil-Refreshs liefen (`MC_DISPLAY_PARTIAL_LIMIT`). Das empfiehlt M5Stack gegen Geisterbilder und Panel-Schäden.
2. **Voll**, wenn das geänderte Rechteck mindestens **60 %** der Fläche deckt (`MC_DISPLAY_FULL_AREA_PCT`), außer im **Seitenmodus**: Solange eine Leinwand mit `canvas_pages` zu sehen ist (der Leser), bleiben auch große Änderungen Teil-Refreshs, damit Umblättern nicht blinkt (`mc_display_set_page_mode`, seit OS 0.31.0). Regel 1 und die Refresh-Art gelten weiter.
3. **Grau**, wenn das Panel Graustufen im Teil-Refresh kann und im geänderten Bereich graue Pixel liegen.
4. sonst **schnell**.

Das PaperMono kann Graustufen nur voll (`partial_gray = false`); der Planer wählt deshalb dort nie „grau“, und der Simulator verhält sich genauso. Grau bleibt bis zum nächsten Voll-Refresh ein Punktraster.

Der Dienst zählt die Refreshs (`mc_display_get_stats`: schnell, grau, voll, Teil-Refreshs seit dem letzten Voll-Refresh).

**Refresh-Art** (seit OS 0.30.0, Einstellungen → „Aktualisieren“, gespeichert unter `os.display`/`mode`; für den Bring-up und als Ausweg, falls Teil-Refreshs auf einem Panel Fehler oder Schlieren zeigen):

| Wahl | `mc_display_mode_t` | Wirkung |
| --- | --- | --- |
| Ausschnitt | `MC_DISPLAY_MODE_WINDOW` | Standard, Regeln wie oben |
| Ganz | `MC_DISPLAY_MODE_FRAME` | Teil-Refreshs gehen über den ganzen Bildschirm statt nur über das geänderte Rechteck (wie `partial_window = false`, aber ohne neu zu flashen) |
| Nur voll | `MC_DISPLAY_MODE_FULL` | jeder Refresh ist ein Voll-Refresh; blinkt bei jeder Änderung, reicht aber für ruhige Bilder wie das Namensschild |

Ein Wechsel macht den nächsten Refresh zu einem Voll-Refresh. C-Apps lesen den Zustand mit `display_info` und setzen die Art mit `display_set_mode` (Recht `SYSTEM`), siehe [Gate-und-Capabilities](Gate-und-Capabilities). Ob 10 Teil-Refreshs bis zum nächsten Voll-Refresh auf dem PaperMono passen, prüft der Gerätetest („Schlieren“), siehe [Apps](Apps#gerätetest).

### Refresh in eigenem Task

Ein E-Paper-Refresh dauert 0,3 bis 2 s. Damit die Oberfläche währenddessen weiterläuft, hat der Dienst einen Task `epd`: `mc_display_flush` kopiert das Bild und kehrt sofort zurück, der Task aktualisiert das Panel. Änderungen während eines Refreshs werden zum **umhüllenden Rechteck** zusammengefasst und im nächsten Refresh nachgezogen. Schlägt ein Refresh fehl, bleibt der Bereich für den nächsten Versuch erhalten. `mc_display_refresh_idle` wartet, bis nichts mehr aussteht (die Shell nutzt das vor dem Schlafen).

### Refresh-Profil im Manifest

Das Manifest einer Store-App kennt das Feld `refresh` (`text` oder `image`). Der Plan sieht es als Hinweis an den Planer vor. Das OS liest und prüft das Feld heute nur; der Planer wertet es **nicht** aus.

## Punktraster

Der Teil-Refresh des SSD1677 ist Schwarz/Weiß. Der Treiber setzt Grau in ein 2 × 2-Punktraster um:

| Stufe | im 2×2-Feld |
| --- | --- |
| weiß | 4 weiße Pixel |
| hellgrau | 3 weiße Pixel, 1 schwarzer (an der Ecke oben links) |
| dunkelgrau | 1 weißes Pixel (Ecke), 3 schwarze |
| schwarz | 4 schwarze Pixel |

Beim nächsten Voll-Refresh erscheinen die echten Graustufen. Graue Flächen erscheinen also nach einem Teil-Refresh als Raster. Wie das auf dem echten Panel aussieht (Symbolkreise, Auswahlleisten, 16-px-Schrift), ist **ungeprüft**. Eine „1-Bit-Ausgabe“ für Text und Dithering sind offene Aufgaben: Weil LVGL Schrift glättet, enthält fast jede Textänderung graue Pixel.

## Scharfe Schrift (Test, ab Mosscode 0.37)

Einstellungen → Anzeige → „Scharfe Schrift (Test)“ (gespeichert, Standard aus). Kanten von Schrift, also Werte zwischen den vier Graustufen, werden schwarz oder weiß, damit Teil-Refreshs dort kein Punktraster zeigen; Flächen in den vier Stufen behalten ihr Grau. Auf dem echten Panel vergleichen. Gate: `mc_gate_display_set_crisp` (Recht `SYSTEM`), WebAssembly `mc_display_set_crisp`; das Feld `crisp` steht in der Anzeige-Info.

## SSD1677-Treiber

`mc_drv_ssd1677` (L2) steuert den SSD1677 des PaperMono mit den im Panel gespeicherten Wellenformen (OTP). Die Abläufe folgen dem ESP-IDF-Beispiel `M5PaperMono-OTP-Demo` von M5Stack (MIT); der Teil-Refresh im Fenster folgt GxEPD2 in der Fassung der Firmware Launcher (GPL-3.0), deshalb steht das OS seit 0.26.0 unter der GPL, siehe [Lizenzen](Lizenzen).

| Eigenschaft | Wert |
| --- | --- |
| Anschluss | SPI2, 20 MHz (wahlweise 40 MHz wie M5GFX), Chip-Select von Hand, DMA-Zwischenpuffer von 4092 Byte im internen RAM |
| Controller-Rahmen | 800 × 480, Zeilen zu 100 Byte; RAM X entspricht der OS-Zeile y, RAM Y der OS-Spalte x |
| Arbeitsspeicher | 5 Ebenen zu 48 000 Byte im PSRAM: schwarz/weiß, zwei Grau-Ebenen, das Bild in RAM 2 und die Maske „grau auf dem Glas“ |

### Voll-Refresh (vier Graustufen)

1. Das Bild wird in zwei Ebenen für die 4-Grau-Wellenform zerlegt (weiß 00, hell 10, dunkel 01, schwarz 11).
2. Hardware- und Software-Reset, Konfiguration (Booster, 480 Gate-Zeilen, Rand), beide Ebenen in RAM 1 und RAM 2 laden, die eingebaute 4-Grau-Wellenform starten (`0x22` = `0xD7`).
3. Danach lädt der Treiber ein Schwarz/Weiß-Abbild (mit Punktraster für Grau) in **beide** RAMs als Basis für die nächsten Teil-Refreshs und schickt den Controller in den Tiefschlaf (Modus 1, das RAM bleibt erhalten).

### Teil-Refresh im Fenster und RAM 2

Der Controller vergleicht beim Teil-Refresh RAM 1 („neu“) mit RAM 2 („vorher“) und kopiert nicht von einem ins andere. Deshalb gilt:

1. Der Treiber schickt nur das geänderte **Fenster** nach RAM 1 (auf ganze Bytes ausgerichtet, also in OS-Zeilen y im Raster von 8) und löst die eingebaute Teil-Wellenform aus (`0x22` = `0xFF`).
2. Danach schreibt er **dasselbe Fenster auch in RAM 2**. Sonst bliebe RAM 2 auf dem Stand des letzten Voll-Refreshs, und ein zurückgeänderter Pixel würde beim nächsten Mal nicht wieder angesteuert.
3. Schlägt dabei etwas fehl, ist RAM 2 unbekannt, und der nächste Refresh wird ein Voll-Refresh.

**Grau auf dem Glas (ab 0.38.2):** Die Teil-Wellenform treibt nur Pixel, deren Bits in RAM 1 und RAM 2 verschieden sind. Ein Pixel, das ein Voll-Refresh grau hinterlassen hat und dessen Punktraster-Wert schon dem Ziel entspricht, bliebe deshalb grau. Der Treiber merkt sich nach jedem Voll-Refresh, welche Pixel grau sind, und schreibt für sie vor dem Teil-Refresh das Gegenteil des Ziels in RAM 2 (nach dem Modell des Glases in FreeInk). Danach gilt das Fenster als schwarz/weiß.

Das Fenster-Verfahren kam mit OS 0.26.0. Davor blieb RAM 2 stehen. Mit `partial_window = false` im Board schickt der Treiber wieder den ganzen Rahmen (Ausweichlösung für den Bring-up; ohne neu zu flashen geht das mit der Refresh-Art „Ganz“).

### Varianten für die Inbetriebnahme

Weil der Treiber noch nie auf dem Panel lief, lassen sich einige Einstellungen in `idf.py menuconfig` → „Mosscode panel (bring-up)“ umschalten (`main/Kconfig.projbuild`, ab Mosscode 0.38.2):

| Variante | Standard | Wirkung |
| --- | --- | --- |
| Waveform des Voll-Refreshs | OTP | statt der Wellenform im Panel eine der Tabellen „quality“ oder „text“ aus M5GFX, die M5Stacks eigene Firmware auf dem PaperMono nutzt (LovyanGFX, FreeBSD-Lizenz, siehe [Lizenzen](Lizenzen)); Auslöser `0x22` = `0xC7` |
| Schwarz-Weiß-Adressierung im Grau-Modus | aus | Grau-Ebenen wie die Schwarz-Weiß-Ebenen (`0x11` = `0x03`) statt mit rückwärts laufendem X; bei den M5GFX-Tabellen immer an |
| Booster `0x40` | aus | letztes Byte des Booster-Softstarts wie M5GFX statt `0x80` |
| SPI 40 MHz | aus | wie M5GFX |
| Grau auf dem Glas treiben | an | siehe oben |
| Teil-Refresh nur im Fenster | an | aus: ganzer Rahmen (wie die Refresh-Art „Ganz“) |

Die Reihenfolge zum Ausprobieren steht in `docs/bringup.md`, Abschnitt 3.

### Ausrichtung

Vier Schalter in der Treiberkonfiguration regeln die Lage und sind erst nach dem ersten Test auf der Hardware festzulegen:

| Schalter | Wirkung |
| --- | --- |
| `flip_x` | links/rechts spiegeln |
| `flip_y` | oben/unten spiegeln |
| `gray_flip_y` | im Grau-Modus läuft RAM X rückwärts (laut Kommentar im M5-Beispiel); `board_papermono.c` setzt ihn |
| `partial_window` | Teil-Refresh nur im Fenster (Standard im Board) |

Die Ausrichtung des E-Papers gehört zu den **ungeprüften** Annahmen, siehe [Hardware-PaperMono](Hardware-PaperMono).

## Canvas und Refresh

Zeigt eine App ein [Canvas](Canvas-und-Assets), landet jeder `canvas_flush` als geänderter Bereich beim Planer: Ein großer Wechsel wird zum Voll-Refresh mit sauberen Graustufen, kleine Änderungen sind schnelle Teil-Refreshs, in denen Grau als Punktraster erscheint.
