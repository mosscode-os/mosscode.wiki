# Canvas und Assets

Mit dem Recht `CANVAS` zeichnet eine App ein eigenes Bild über den ganzen Bildschirm, und mit den Dateien im Paket (Assets) bringt sie Bilder, Schriften und Daten mit; diese Seite beschreibt beides am Beispiel des Namensschilds (Gate-ABI 0.12).

## Wann ein Canvas?

Normalerweise beschreibt eine App ihre Seite als Widget-Baum, und das OS zeichnet; das hält das Aussehen einheitlich, schont das E-Paper und ist schnell. Ein Canvas ist für Dinge, die Widgets nicht können: Grafiken, Abzeichen, Spiele. Dafür trägt die App selbst die Verantwortung für Speicher (das Canvas kostet 375 KiB PSRAM im OS, die App selbst hat nur 64 KiB) und für sparsame Refreshs.

## Ablauf

```c
mc_canvas_show(1);                      /* Canvas zeigen, startet weiß */
mc_canvas_fill(0, 0, MC_CANVAS_W, MC_CANVAS_H, MC_CANVAS_WHITE);
mc_canvas_draw(x, y, w, h, pixels, len); /* Teile zeichnen, auch in Streifen */
mc_canvas_flush();                       /* auf den Bildschirm bringen */
...
mc_canvas_show(0);                      /* zurück zur Widget-Seite */
```

| Eigenschaft | Wert |
| --- | --- |
| Größe | 480 × 800 Pixel, Hochformat, ganzer Bildschirm **ohne** Statusleiste |
| Stufen | vier Graustufen: `MC_CANVAS_BLACK` 0, `MC_CANVAS_DARK` 1, `MC_CANVAS_LIGHT` 2, `MC_CANVAS_WHITE` 3 |
| Recht | `CANVAS` |
| Speicher im OS | 480 × 800 Byte = 375 KiB PSRAM je App, für höchstens 2 Canvases gleichzeitig (Quote `os.canvas`) |
| Ebene | über der Statusleiste und dem App-Bereich; Tastatur, Weckhinweis und Ruhebildschirm liegen darüber |

Das OS legt je App ein 8-Bit-Bild (LVGL-Canvas) an, in das `mc_canvas_draw` und `mc_canvas_fill` zeichnen. `mc_canvas_flush` meldet nur das geänderte Rechteck; wie es auf das Panel kommt, entscheidet der Refresh-Planer (siehe [Display-und-E-Paper](Display-und-E-Paper)).

## Pixelformat

`mc_canvas_draw(x, y, w, h, px, len)` kopiert ein Rechteck aus dem Speicher der App:

- 2 Bit je Pixel, 4 Pixel je Byte.
- Der **linkeste** Pixel liegt in den **hohen** Bits: Pixel 0 in den Bits 7 und 6, Pixel 1 in 5 und 4, Pixel 2 in 3 und 2, Pixel 3 in 1 und 0.
- Jede Zeile beginnt auf einem neuen Byte; eine Zeile hat `(w + 3) / 4` Byte.
- `len` ist die Größe von `px` und muss mindestens `(w + 3) / 4 * h` betragen, sonst `MC_ERR_INVALID_ARG`.
- Teile außerhalb des Canvas werden abgeschnitten; `w` und `h` dürfen höchstens 800 sein.
- Die Werte entsprechen den Stufen des Panels (0 = schwarz bis 3 = weiß). Das ist dasselbe Format wie der Framebuffer des OS.

```c
/* Pixel (i) einer Zeile lesen */
int level = (row[i >> 2] >> ((3 - (i & 3)) * 2)) & 3;
```

`mc_canvas_fill(x, y, w, h, level)` füllt ein Rechteck mit einer Stufe.

## Tipps für gutes Zeichnen

- **In Streifen arbeiten.** Eine App hat nur 64 KiB. Ein ganzes Bild (96 000 Byte) passt nicht. Setze das Bild in Streifen zusammen (das Namensschild nimmt 20 Zeilen) und schicke jeden Streifen mit `mc_canvas_draw`.
- **Einmal flushen.** Zeichne zuerst alles und rufe dann `mc_canvas_flush` einmal auf. Jeder Flush kostet einen Refresh.
- **Große Wechsel sind Voll-Refreshs.** Deckt die Änderung mindestens 60 % der Fläche (oder sind schon 10 Teil-Refreshs vergangen), macht das OS einen Voll-Refresh mit sauberen Graustufen. Das flackert, sieht aber am besten aus.
- **Kleine Änderungen sind schnell, aber nur schwarz/weiß.** Grau erscheint dabei als Punktraster bis zum nächsten Voll-Refresh. Plane Bereiche, die sich oft ändern (Editor-Zeilen), in kontrastreichen Farben.
- **Vorab berechnen.** Der Interpreter ist langsam. Bilder und Schriften vorab als Bitmaps ablegen (siehe Assets), statt sie zur Laufzeit zu rendern. Es gibt in einer App weder einen SVG- noch einen TrueType-Renderer.
- **Statische Puffer.** Es gibt keinen Heap; reserviere Puffer als globale Arrays.

## Tipps und langes Drücken

- Ein **Tipp** auf das Canvas kommt als Ereignis `MC_UI_EV_TAP` mit `id = MC_UI_ROOT` und `value = x << 16 | y`:

```c
if (ev.kind == MC_UI_EV_TAP) {
    int x = ev.value >> 16;
    int y = ev.value & 0xFFFF;
}
```

- Ein **langes Drücken** auf das Canvas führt **immer** zum Startbildschirm, wie die Pille „‹ App“ in der Statusleiste. Das gilt für jedes Canvas; die App kann es nicht abfangen. Hat die App das Recht `BACKGROUND`, läuft sie weiter und zeigt ihr Canvas wieder, wenn sie zurück im Vordergrund ist; ohne `BACKGROUND` bekommt sie `MC_UI_EV_QUIT` und endet (siehe [Oberflaeche-und-Shell](Oberflaeche-und-Shell)).
- Endet die App, verschwinden Canvas und Seite.
- Für eine Eingabe (z. B. einen Namen) schaltet die App mit `mc_canvas_show(0)` auf ihre Widget-Seite zurück, nutzt ein Eingabefeld mit der OS-Tastatur und zeigt danach das Canvas wieder.

## Im Ruhezustand

Zeigt eine App ein Canvas, bleibt es im Ruhezustand **stehen**, statt dass der Ruhebildschirm erscheint. Das E-Paper hält das Bild ohne Strom. So eignet sich ein Canvas für Namensschilder und Abzeichen. Siehe [Energie](Energie).

## Dateien im Paket (Assets)

Eine App bringt Dateien in `assets/` ihres `.spore`-Pakets mit und liest sie **ohne Recht** nur lesend:

```c
int32_t size = mc_asset_size("citizen.bin");           /* Größe oder Fehler */
int32_t got  = mc_asset_read("citizen.bin", offset, buf, len);
```

| Regel | Wert |
| --- | --- |
| Name | wie im Paket, ohne `assets/`; nur `[A-Za-z0-9._-]`, nicht mit `.` am Anfang, höchstens 47 Zeichen |
| Anzahl | das OS merkt sich beim Prüfen bis zu 8 Dateien je Paket |
| Größe | durch das Paket begrenzt (höchstens 4 MiB insgesamt); gelesen wird in Stücken, weil die App nur 64 KiB hat |
| Unbekannte Namen, Apps ohne Paket | `MC_ERR_NOT_FOUND` |
| Signatur | wird beim Lesen nicht noch einmal geprüft; die Daten sind für die App Eingabe wie jede andere |
| Entwicklermodus | eine entpackte App liest aus dem Ordner `assets/` neben ihrer `app.json` |

Einpacken: `assets/` neben `app.json` legen; `tools/pack-app.sh` und `spore pack` nehmen den Ordner mit. Siehe [App-Entwicklung](App-Entwicklung).

## Beispiel: das Namensschild

Das Namensschild [40C3_Namebadge](40C3-Namebadge) zeigt beides:

- **Canvas:** Es zeichnet Logo, Motto, Avatar, Name und die Editorzeilen selbst. Den Avatar setzt es in Streifen von 20 Zeilen aus mehreren Teilen zusammen (Körper, Kopf, Mund, Nase, Augen), jeder Streifen geht mit `mc_canvas_draw` zum OS, am Ende ein einziger `mc_canvas_flush`.
- **Assets:** `assets/citizen.bin` hält 45 Teile und das Logo (lauflängenkodiert in 4 Stufen, schon an ihrer Stelle im Avatar-Feld), `assets/fonts.bin` die Bitmap-Schriften (1 Bit). Die App liest nur die Teile, die sie gerade braucht, in kleinen Stücken (Puffer von 2 KiB).
- **Vorab gerastert:** Teile und Schriften werden mit `tools/gen_assets.py` aus dem Designpaket des Kongresses erzeugt und liegen fertig im Repo. Grund: kein SVG- oder TrueType-Renderer in 64 KiB, und die Daten passen nicht in den linearen Speicher.
- **Speichern:** Namen und gewählte Teile bleiben im Schlüssel-Wert-Speicher (`mc_kv_set`).
- **Rechte:** nur `CANVAS`; keine SD-Karte nötig.

Das Manifest des Namensschilds verlangt `os_min` 0.12 und 160 KiB `psram_kib`:

```json
{
  "id": "org.mosscode.namebadge",
  "name": "40C3_Namebadge",
  "version": "1.1.0",
  "os_min": "0.12",
  "entry": "app.wasm",
  "caps": ["CANVAS"],
  "psram_kib": 160,
  "icon": "user"
}
```

(gekürzt um `category` und `description`)
