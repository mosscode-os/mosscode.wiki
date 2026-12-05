# Sprachen und Übersetzungen

Mosscode spricht Deutsch und Englisch ab Werk; weitere Sprachen kommen als Sprachpakete aus dem Store. Diese Seite zeigt, wie du die Sprache wechselst und Pakete installierst, und wie Entwickler Texte für das OS, für C-Apps und für WebAssembly-Apps übersetzen und ein eigenes Sprachpaket bauen (ab OS 0.27.0, Gate-ABI 0.14).

## Für Nutzer

### Sprache wechseln

Einstellungen → Karte „Sprache“: Die Liste zeigt alle installierten Sprachen, ein Häkchen markiert die aktive. Deutsch ist die Voreinstellung. Darunter steht der Hinweis „Weitere Sprachen gibt es im Store.“

Beim Wechsel:

- Die Texte der Shell ändern sich sofort.
- Laufende Apps bekommen `MC_UI_EV_QUIT` und werden in der neuen Sprache neu gestartet: die App im Vordergrund im Vordergrund, Apps im Hintergrund im Hintergrund.
- Mitteilungen, die es schon gibt, behalten ihre Sprache.

Die Wahl bleibt gespeichert (Besitzer `os.lang`).

### Weitere Sprachen installieren

Der Store zeigt Sprachpakete in einem eigenen Abschnitt „Sprachen“. Die Installation läuft wie bei Apps (Signatur, Update mit `.prev`, Wiederherstellung, siehe [Store-und-Spores](Store-und-Spores)), aber ohne Rechte-Dialog, weil ein Sprachpaket keine Rechte hat. In der App-Liste erscheint es nicht. Danach taucht die Sprache in den Einstellungen auf.

Fehlt das Paket der gewählten Sprache (zum Beispiel nach dem Entfernen), zeigt das OS Englisch; die Wahl bleibt gespeichert und gilt wieder, sobald das Paket da ist.

Die Bildschirmtastatur hat eigene Layouts: Wechselst du die Sprache, schaltet das OS das Layout ein, das die Sprache vorschlägt (Deutsch `de-qwertz`, Englisch `en-qwerty`, Französisch `fr-azerty`, Polnisch `pl`), sofern es installiert ist. Siehe [Tastaturen](Tastaturen).

Sprachpakete gibt es für **Französisch** (`org.mosscode.lang-fr`) und **Polnisch** (`org.mosscode.lang-pl`). Beide übersetzen alle Texte des OS, der eingebauten Apps und der Store-Apps; das polnische bringt Schriften für ą, ć, ę, ł, ń, ś, ź, ż mit, das französische für œ, Œ und Ÿ. Die Übersetzungen sind maschinell erstellt und noch nicht von Muttersprachlern gegengelesen.

## Wie das OS einen Text findet

Der Dienst `mc_lang` (L3, siehe [Architektur](Architektur)) sucht in dieser Reihenfolge:

1. das Sprachpaket der aktiven Sprache,
2. Englisch,
3. Deutsch.

So bleibt jeder Text lesbar, auch wenn ein Paket nur einen Teil übersetzt.

## Für Entwickler

Es gibt vier Wege, je nachdem, was übersetzt wird.

| Was | Wie | Datei |
| --- | --- | --- |
| OS und eingebaute C-Apps | Tabellen aus `strings.tsv`, vom Generator in C-Code übersetzt | `strings.tsv` je Komponente oder App |
| Store-Apps (WebAssembly) | Schlüssel in `assets/strings.txt` | im Paket |
| Name und Beschreibung im Store | Feld `i18n` | `app.json` |
| weitere Sprache für alles | Sprachpaket | eigenes Paket vom Typ `lang` |

### OS und eingebaute C-Apps: `strings.tsv`

Jede Komponente oder App hat eine `strings.tsv`. Kopfzeilen mit `#` nennen den Besitzer und den Namen der Tabelle, die Zeilen haben die Form `Schlüssel<TAB>de<TAB>en`:

```
# owner: os.mosscode.notes
# table: notes_texts
title	Notizen	Notes
empty	Noch keine Notizen.	No notes yet.
```

`tools/lang/gen_strings.py` erzeugt daraus `<table>.h` und `<table>.c`. Beide Dateien sind eingecheckt; die CI prüft, dass sie zur `strings.tsv` passen (siehe [CI-und-Tests](CI-und-Tests)). Der Generator hat eigene Unit-Tests.

- **Platzhalter** stehen als `{1}` bis `{9}`, nicht als printf-Format. Sie sind in jeder Sprache dieselben; der Generator prüft das. `mc_text_fmt` und `mc_text_copy` (in `mc_base`) setzen sie ein.
- **C-Apps** holen Texte mit `mc_gate_text(app, &tabelle, id)`. Die Felder `.texts` und `.name_text` im Manifest liefern den übersetzten App-Namen.
- **Task-Namen** kommen vom letzten Teil der App-ID, nicht vom Anzeigenamen. So findet die Absturzzuordnung die App auch nach einem Sprachwechsel.
- Der Besitzer (`# owner:`) ist der Abschnittsname, unter dem ein Sprachpaket diese Tabelle übersetzt, zum Beispiel `os.shell`, `os.clock` oder `os.mosscode.settings`.

### Store-Apps (WebAssembly): `assets/strings.txt`

Die App bringt ihre Texte als Asset mit, ein Abschnitt je Sprache:

```
[de]
title=Zähler
count={1} Klicks
[en]
title=Counter
count={1} clicks
```

Escapes sind `\n` und `\\`. Platzhalter sind `{1}` bis `{9}` und in jeder Sprache für denselben Schlüssel gleich.

| Import oder Hilfsfunktion | Wirkung |
| --- | --- |
| `mc_text(key, buf, size)` | Text in der aktiven Sprache; Länge oder Fehler. Nicht gefunden: der Schlüssel selbst und `MC_ERR_NOT_FOUND` |
| `mc_lang_get(buf, size)` | Code der aktiven Sprache, zum Beispiel `de` |
| `mc_tr(key)` | wie `mc_text`, liefert den Text direkt; 8 Puffer zu je 160 Byte wechseln reihum |
| `mc_text_fmt(buf, size, vorlage, …)` | setzt die Platzhalter ein, zum Beispiel `mc_text_fmt(buf, sizeof(buf), mc_tr("count"), mc_itoa(n, num))` |

`mc_text` sucht zuerst im Sprachpaket (Abschnitt mit der App-ID), dann in der `strings.txt` der App in der aktiven Sprache, in Englisch, in Deutsch. Setze `os_min` auf `"0.14"` (für `mc_text_n` ab Mosscode 0.37 auf `"0.22"`). Wechselt die Sprache, beendet das OS die App und startet sie neu; lies Texte also beim Start.

**Name und Beschreibung** in anderen Sprachen stehen in `app.json`:

```json
"i18n": {"en": {"name": "Counter", "description": "Counts clicks."}}
```

`spore index` übernimmt `i18n` in den Katalog. Namen im Store und auf dem Startbildschirm folgen einem Sprachwechsel, ohne dass das OS die Apps neu einlesen muss.

`spore pack` prüft `strings.txt`: gültige Zeilen und dieselben Platzhalter je Schlüssel in allen Sprachen.

### Ein Sprachpaket bauen

Ein Sprachpaket ist ein `.spore` ohne Modul und ohne Rechte (mit Rechten oder Modul lehnt das OS es ab). Sein `app.json`:

```json
{
  "id": "org.mosscode.lang-pl",
  "type": "lang",
  "lang": "pl",
  "lang_name": "Polski",
  "name": "Polnisch",
  "version": "1.0.0",
  "os_min": "0.14"
}
```

| Feld | Inhalt |
| --- | --- |
| `type` | `lang` |
| `lang` | Sprachcode: zwei oder drei Kleinbuchstaben, optional mit Zusatz wie `pt-br`; `de` und `en` sind eingebaut |
| `lang_name` | Name der Sprache in dieser Sprache, höchstens 31 Zeichen |

**`assets/strings.txt`** hat einen Abschnitt je Besitzer: `[os.shell]`, `[os.clock]`, `[os.mosscode.settings]`, `[org.mosscode.counter]` und so weiter. Besitzer ist das `# owner:` der Tabelle oder die ID der App. Übersetzt das Paket einen Text nicht, gilt Englisch. Ein Text mit einem Platzhalter, den der deutsche Text nicht hat, wird ignoriert.

**Schriften** (optional) liegen als LVGL-Binärschriften in `assets/`: `font-16.bin`, `font-20.bin`, `font-28.bin`, `font-mono-20.bin`, `font-mono-48.bin`. Sie hängen als Ersatzschrift an den eingebauten IBM-Plex-Schriften und gelten nur für Zeichen jenseits von Latin-1. Das OS lädt sie in den PSRAM, siehe [Display-und-E-Paper](Display-und-E-Paper).

Das Werkzeug macht das meiste:

```sh
tools/lang/make_pack.py ORDNER [--range BEREICH]
```

`ORDNER` enthält `app.json` und `assets/strings.txt`. Das Skript sucht die Zeichen, die den eingebauten Schriften fehlen, baut die Schriften aus IBM Plex mit `lv_font_conv` und packt das Paket mit `spore`. `--range` fügt weitere Zeichen hinzu, zum Beispiel das ganze Alphabet für Nachrichten und Namen (`0x104-0x107,0x118,0x119`). Fehlen keine Zeichen, gibt es keine Schriften. `--fonts-only` schreibt nur die Schriften; gepackt wird dann wie eine App mit `pack-app.sh` aus dem SDK (ab SDK 0.10.1 versteht es Sprachpakete), so wie es die Paket-Repos mit `./build.sh` (und `./build.sh --fonts`) tun. Die Schriften stehen unter der SIL Open Font License; ihr Text gehört mit ins Paket (`assets/LICENSE-IBMPlex.txt`).

Ob ein Paket vollständig ist, zeigt `tools/lang/check_pack.py`:

```sh
tools/lang/check_pack.py PAKET/assets/strings.txt --app org.mosscode.counter=../apps/counter/assets/strings.txt …
tools/lang/check_pack.py --export texte.tsv --app …   # alle Texte (Besitzer, Schlüssel, de, en) zum Übersetzen
```

Es vergleicht das Paket mit allen `strings.tsv` des OS und den angegebenen Store-Apps: fehlende Schlüssel (bleiben englisch), unbekannte Schlüssel und Platzhalter, die vom deutschen Text abweichen. Die CI prüft so das Testpaket, damit umbenannte Schlüssel auffallen.

Ansehen lässt sich eine Sprache im Simulator: `mc_sim --tour --lang fr --sd KARTE --catalog-key SCHLÜSSEL.pub --shots ORDNER` öffnet nacheinander Start und alle eingebauten Apps und speichert je ein Bild (auch mit `--headless`); das Paket muss signiert auf der Karte liegen.

Im Repo liegt das Testpaket `test/store/lang-pl` (Polnisch, nur einige Texte, mit Schrift). Die Simulator-Demo wechselt auf Englisch, installiert es aus dem Demo-Katalog, prüft polnischen Text und die Schrift und wechselt zurück auf Deutsch.

### Mehrzahlformen (ab Mosscode 0.37)

Texte mit einer Zahl haben in `strings.tsv` zwei Zeilen: `KEY.one` und `KEY.other`; für Deutsch und Englisch reicht das. Sprachpakete dürfen `KEY.zero`, `KEY.two`, `KEY.few` und `KEY.many` ergänzen, wo ihre Sprache sie braucht. Die Platzhalter stehen wie in `KEY.other`. Fehlt eine Form, gilt `KEY.other`.

Welche Form zu einer ganzen Zahl gehört, bestimmt eine feste Tabelle im OS (nach CLDR), nicht das Paket:

| Sprachen | Regel |
| --- | --- |
| Polnisch | 1 `one`; 2 bis 4 außer 12 bis 14 `few`; sonst `many` |
| Russisch, Ukrainisch, Tschechisch, Slowakisch, Kroatisch, Serbisch, Bosnisch, Slowenisch, Litauisch, Lettisch, Rumänisch, Arabisch, Hebräisch, Irisch, Walisisch | eigene Regeln mit `one`, `few`, `many`, `two`, `zero` je nach Sprache |
| Französisch, brasilianisches Portugiesisch | 0 zählt wie 1 (`one`) |
| Japanisch, Chinesisch, Koreanisch u. a. | nur `other` |

Für Apps gibt es `mc_gate_text_n` (C-Apps) und `mc_text_n(key, n, buf, size)` (WebAssembly); beide suchen `KEY.<Form>` zur Zahl `n`, sonst `KEY.other`. `tools/lang/check_pack.py` akzeptiert die Zusatzformen. Sprachpakete mit echten Mehrzahlformen brauchen `os_min` `"0.22"`.

### Grenzen

| Grenze | Wert |
| --- | --- |
| `strings.txt` eines Sprachpakets | höchstens 128 KiB |
| `strings.txt` einer App | höchstens 32 KiB |
| Dateien aus `assets/` je Paket | höchstens 8 |
| Pluralformen | `one` und `other`, ab Mosscode 0.37 je nach Sprache weitere (siehe „Mehrzahlformen“) |
| Tastatur | eigene Layouts, siehe [Tastaturen](Tastaturen) |
| Sprachpakete gleichzeitig | höchstens 8 |

Eingebaut sind nur Deutsch und Englisch, damit der Flash reicht; alles andere kommt aus dem Store.
