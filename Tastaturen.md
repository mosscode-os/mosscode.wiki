# Tastaturen und Layouts

Die Bildschirmtastatur des OS kennt Deutsch (QWERTZ) und Englisch (US-QWERTY) ab Werk; weitere Layouts kommen als Tastaturpakete aus dem Store. Diese Seite zeigt, wie du Layouts wählst und installierst, und wie Entwickler ein eigenes Layout bauen (ab OS 0.28.0, Gate-ABI 0.15).

## Für Nutzer

### Layout wählen

In den Einstellungen zeigt die Karte „Tastatur“ alle Layouts. Ein Tipp schaltet ein Layout an oder aus; mindestens eines bleibt immer an. Bis zu vier Layouts können gleichzeitig aktiv sein.

Sind mehrere aktiv, zeigt die Tastatur unten eine Tastaturtaste (Symbol ⌨). Sie wechselt der Reihe nach zwischen den aktiven Layouts. Die Wahl bleibt gespeichert (Besitzer `os.keyboard`).

### Weitere Layouts installieren

Der Store zeigt Tastaturen in einem eigenen Abschnitt „Tastaturen“. Die Installation läuft wie bei Apps (Signatur, Update mit `.prev`, Wiederherstellung, siehe [Store-und-Spores](Store-und-Spores)), aber ohne Rechte-Dialog, weil ein Tastaturpaket keine Rechte hat. In der App-Liste erscheint es nicht. Danach steht das Layout in den Einstellungen unter „Tastatur“; Antippen schaltet es an.

Es gibt Pakete für **Französisch** (AZERTY, `org.mosscode.kbd-fr`) und **Polnisch** (Programmierer-QWERTY, `org.mosscode.kbd-pl`). Höchstens 8 Tastaturpakete sind gleichzeitig installierbar.

### Sonderzeichen

Jede Tastatur hat vier Ebenen:

| Ebene | Inhalt |
| --- | --- |
| klein | Kleinbuchstaben |
| groß | Großbuchstaben; die Umschalttaste gilt nur für **einen** Buchstaben, danach geht es zurück auf klein |
| Zeichen | Ziffern und Zeichen; hat ein Layout keine eigene, gilt die eingebaute |
| Extra | Sonderbuchstaben wie ą, ę, ł; die Taste dafür trägt die Beschriftung aus dem Layout (z. B. `ąę`) |

Die Umschalttaste war vor 0.28.0 dauerhaft: Die große Ebene blieb, bis man zurückschaltete.

### Sprache und Layout

Wechselst du die Sprache in den Einstellungen, schaltet das OS das Layout ein und wählt es, das die Sprache vorschlägt, **wenn es installiert ist**. Ab Werk: Deutsch schlägt `de-qwertz` vor, Englisch `en-qwerty`; die Sprachpakete 1.1.0 schlagen `fr-azerty` und `pl` vor. Beim Start stellt das OS die Wahl nur wieder her und schaltet nichts um. Siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen).

### Schriften

Die Tastatur zeigt ihre Zeichen mit der Schriftkette eingebaut, dann Sprachpaket, dann Tastaturpaket. Polnische Buchstaben mit der polnischen Tastatur erscheinen also auch bei deutscher Oberfläche. Die Schriften eines Tastaturpakets lädt ein kleiner Hilfstask, weil die Tastaturtaste im UI-Thread umschaltet. Siehe [Display-und-E-Paper](Display-und-E-Paper).

## Für Entwickler

### `layout.txt`

Ein Tastaturpaket enthält `assets/layout.txt` (höchstens 8 KiB, UTF-8). Das Format steht im Kopf von `components/mc_kbd/include/mc_kbd.h`; die eingebauten Layouts nutzen dasselbe Format.

```
# Polnisch (Programmierer-QWERTY)
extra=ąę
[lower]
q w e r t y u i o p
a s d f g h j k l
{shift} z x c v b n m {bksp}
{sym} {extra} , {space} . {enter}
[upper]
Q W E R T Y U I O P
A S D F G H J K L
{shift} Z X C V B N M {bksp}
{sym} {extra} , {space} . {enter}
[extra]
ą ć ę ł ń ó ś ź ż
Ą Ć Ę Ł Ń Ó Ś Ź Ż
{abc} {space} {bksp}
```

- `#` beginnt einen Kommentar. `extra=...` ist die Beschriftung der Taste `{extra}`.
- Ebenen: `[lower]` (Pflicht), `[upper]`, `[extra]`, `[symbols]`. Jede Zeile unter einer Ebene ist eine Tastenreihe, die Tasten stehen durch Leerzeichen getrennt.
- Eine Taste ist ein Text in UTF-8 (bis 11 Byte) oder eine Sondertaste.

| Sondertaste | Wirkung |
| --- | --- |
| `{shift}` | Umschalten auf die große Ebene für einen Buchstaben (braucht `[upper]`) |
| `{bksp}` | Rücktaste |
| `{sym}` | auf die Zeichen-Ebene |
| `{abc}` | zurück auf die Buchstaben (nötig in `[extra]` und `[symbols]`) |
| `{extra}` | auf die Extra-Ebene (braucht `[extra]` und `extra=`) |
| `{space}` | Leertaste, füllt den Rest der Reihe |
| `{enter}` | Bestätigen |
| `{gap}` | unsichtbare Lücke |

Die Tastaturtaste setzt das OS selbst, wenn mehrere Layouts aktiv sind.

**Breiten:** Ein Buchstabe ist 2 Einheiten breit, eine Sondertaste 3, `{gap}` 1; `{space}` füllt die Reihe. Kürzere Reihen zentriert das OS mit unsichtbarem Rand, damit Buchstaben in jeder Reihe einer Ebene gleich breit sind.

**Grenzen:**

| Grenze | Wert |
| --- | --- |
| `layout.txt` | höchstens 8 KiB |
| Reihen je Ebene | höchstens 5 |
| Tasten je Reihe | höchstens 14 |
| Text einer Taste | höchstens 11 Byte |
| Layout-Code | `[a-z0-9-]`, 2 bis 15 Zeichen, nicht mit `-` am Anfang oder Ende |
| aktive Layouts | höchstens 4 |
| installierte Tastaturpakete | höchstens 8 |

Der Parser lehnt unter anderem ab: unbekannte oder doppelte Ebenen, Tasten außerhalb einer Ebene, leere Reihen, `[lower]` ohne `{bksp}` und `{enter}`, `{shift}` ohne `[upper]`, `{extra}` ohne `[extra]` und `extra=`, `[extra]` oder `[symbols]` ohne `{abc}`.

### Paket

Ein Tastaturpaket ist ein `.spore` mit `"type": "keyboard"` in `app.json`, ohne Modul und ohne Rechte. Es liegt wie eine App unter `/sd/apps/<id>/`.

```json
{
  "id": "org.mosscode.kbd-pl",
  "type": "keyboard",
  "layout": "pl",
  "layout_name": "Polski (QWERTY)",
  "name": "Tastatur Polnisch",
  "version": "1.0.0",
  "os_min": "0.15",
  "category": "Tastaturen"
}
```

| Feld | Bedeutung |
| --- | --- |
| `type` | `"keyboard"` |
| `layout` | Layout-Code (Regel siehe oben) |
| `layout_name` | Name in der Liste der Einstellungen |
| `os_min` | `"0.15"` |

Ein Sprachpaket kann ein Layout vorschlagen: Das Feld `keyboard` (ein Layout-Code) steht dann in seiner `app.json`. Die Felder `layout`, `layout_name` und `keyboard` sind in anderen Pakettypen ein Fehler.

Mit Zeichen, die den eingebauten Schriften fehlen, gehören Schriften ins Paket (`assets/font-*.bin`, LVGL-Binärformat, wie bei Sprachpaketen). `tools/lang/make_pack.py` liest dafür auch die Zeichen aus `layout.txt` und der Beschriftung `extra=`.

### Bauen

Die Paket-Repos [kbd-fr](https://github.com/mosscode-os/kbd-fr) und [kbd-pl](https://github.com/mosscode-os/kbd-pl) bauen mit `./build.sh` (`./build.sh --fonts` erzeugt vorher die Schriften). `pack-app.sh` aus dem SDK (ab 0.10.2) packt auch `"type": "keyboard"`. `spore pack` prüft dabei `layout.txt` mit demselben Parser wie das Gerät und meldet Zeile und Grund.

### Gate

Zwei Funktionen ab Gate-ABI 0.15, nur für eingebaute C-Apps (WebAssembly bekommt keine neuen Importe):

| Funktion | Recht | Wirkung |
| --- | --- | --- |
| `mc_gate_kbd_info(app, index, out)` | frei | Code, Name und Zustand (aktiv, aktuell) eines Layouts |
| `mc_gate_kbd_set_active(app, code, on)` | `SYSTEM` | Layout an- oder ausschalten (das letzte aktive bleibt an) |

Einträge des Store-Katalogs haben `is_keyboard` und `layout` (`mc_store_entry_t`). Siehe [Gate-und-Capabilities](Gate-und-Capabilities).

### Tests

`test_kbd.c` prüft Parser, eingebaute Layouts und Auswahl; ein Tastaturtest in `test_shell.c` die Tastatur der Shell. Die Simulator-Demo hat den Abschnitt „Keyboards“, siehe [CI-und-Tests](CI-und-Tests) und [Simulator](Simulator).
