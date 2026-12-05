# Oberfläche und Shell

Die Shell (Schicht L5) startet und beendet Apps, baut Statusleiste und Startbildschirm und setzt die Widget-Bäume der Apps in LVGL um; diese Seite beschreibt die Oberfläche „Moospolster“, alle Widgets, die Tastatur, Mitteilungen, den Ruhebildschirm und das Ausschalten.

![Startbildschirm](images/01-startbildschirm.png)

*Bilder auf dieser Wiki-Seite stammen aus dem Simulator. Der farbige Rahmen zeigt nur im Simulator den gewählten Refresh (siehe [Simulator](Simulator)).*

## Die Shell

| Aufgabe | Wie |
| --- | --- |
| Apps anmelden | `mc_shell_register`; eingebaute Apps beim Boot, Store-Apps über den Paketdienst |
| Starten | `mc_shell_launch` startet eine App in eigenem, gebuchtem Task im Hintergrund; `mc_shell_open` verhält sich wie ein Tipp im Launcher: starten und in den Vordergrund holen |
| Vordergrund | genau eine App ist sichtbar; Hintergrund-Apps melden sich über Mitteilungen |
| Beenden | `mc_shell_stop` schickt `MC_UI_EV_QUIT` und wartet 3 s, danach Abbruch (nur WebAssembly) oder Hinweis |
| Seiten | jede App bekommt eine Seite (LVGL-Container) und eine Tabelle ihrer Widgets, adressiert über IDs |
| Eigenes Bild | Canvas statt Seite, siehe [Canvas-und-Assets](Canvas-und-Assets) |

Wichtige Regeln:

- **Nur die Vordergrund-App ist sichtbar.** Änderungen einer Hintergrund-App wirken, wenn sie wieder vorn ist.
- Die Shell aktualisiert die Oberfläche nur im UI-Thread: Listener setzen ein Flag, ein LVGL-Timer (250 ms) übernimmt. So gibt es keinen Deadlock auf der UI-Sperre. Billig, denn nur geänderte Texte lösen einen E-Paper-Refresh aus.
- Leert eine App ihre Seite ganz, springt die Shell an den Seitenanfang.
- Apps, die nicht über die Shell gestartet wurden, haben keine Seite; UI-Aufrufe liefern dann `MC_ERR_NOT_SUPPORTED`.
- Hilfscontainer der Shell sind nicht antippbar, damit Tipps auf Text bei der Zeile oder Karte ankommen.

## Design „Moospolster“

Die Oberfläche ist weich und rund (Entwurf „Richtung A“). Ein feines Punktraster im Hintergrund wurde ausprobiert und wieder entfernt; die Flächen bleiben Papierweiß.

| Element | Aussehen |
| --- | --- |
| Farben | vier Stufen wie die vier Graustufen des Panels: `MC_COLOR_INK` (schwarz), `MC_COLOR_DARK`, `MC_COLOR_LIGHT`, `MC_COLOR_PAPER` (weiß) |
| Flächen | Papier mit schwarzer Kontur und runden Ecken; Hellgrau für Spuren und Symbolkreise |
| Buttons, Eingabefelder | Pillen; gedrückt schwarz mit weißer Schrift |
| Schalter | aus = Ring mit schwarzem Knopf, an = schwarz mit Papierknopf |
| Schrift | IBM Plex Sans 16/20/28 px und IBM Plex Mono für Zahlen (20/48 px, Ziffern 72/120 px) mit Umlauten; Symbol-Schriften (Font Awesome) 20/32 px |
| Grafiken | Moos-Bilder (Uhrkarte, Ruhebildschirm, Widget „moos“), erzeugt von `tools/art/gen_art.py` als 1-Bit-Bilder |

Das Theme baut auf dem Mono-Theme von LVGL auf. Die Schriften heißen `mc_font_*`, weil „Plex“ ein reservierter Schriftname ist; Lizenzen stehen unter [Lizenzen](Lizenzen).

### Statusleiste

Die Leiste ist 44 px hoch.

- Links: auf dem Startbildschirm der Name „Mosscode“, in einer App eine helle Pille „‹ AppName“, die zurück zum Start führt.
- Rechts: eine Glocke als Pille mit der Zahl ungelesener Mitteilungen (antippen markiert alle als gelesen), der Akku mit Prozentzahl und in einer App die Uhrzeit. Der Akku wird einmal pro Minute gelesen, während des Ladens zeigt er das Lade-Symbol.

![Eine App mit Statusleiste](images/02-uhr.png)

### Startbildschirm

- Oben die schwarze **Uhrkarte** mit Datum, Uhrzeit (72 px), dem nächsten Wecker und dem Timer sowie dem Moospolster in der Ecke. Ist die Uhr nicht gestellt, steht dort „Uhrzeit nicht gestellt“.
- Darunter die **App-Symbole**: runde Symbole, vier je Reihe, Name darunter, ein Zähler ungelesener Mitteilungen am Rand.
- Darunter **Mitteilungen** als Karten (die neuesten drei) mit Symbol, App, Uhrzeit und Text; ein Tipp öffnet die App, „Alle löschen“ leert die Liste.

### Zurück und Hintergrund

Die Pille „‹ App“ bringt zum Start. Eine App ohne `BACKGROUND` (oder im abgesicherten Modus) bekommt dabei `MC_UI_EV_QUIT` mit Frist; mit `BACKGROUND` bekommt sie nur `MC_UI_EV_BACKGROUND` und läuft weiter. Ab Mosscode 0.38 wird eine App ohne `BACKGROUND` nicht mehr beendet, sondern pausiert (höchstens 3, siehe [Architektur](Architektur)); sie macht beim erneuten Öffnen dort weiter, wo sie war.

## Sprache

Beim Sprachwechsel (Einstellungen → Sprache) ändern sich die Texte der Shell sofort. Die Shell bittet alle laufenden Apps mit `MC_UI_EV_QUIT` zu enden und startet sie in der neuen Sprache neu: die App im Vordergrund im Vordergrund, Apps im Hintergrund im Hintergrund. Schon vorhandene Mitteilungen behalten ihre Sprache. Task-Namen kommen vom letzten Teil der App-ID, nicht vom Anzeigenamen; so findet die Absturzzuordnung die App auch nach einem Wechsel. Mehr: [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen).

## Widgets

Eine App beschreibt ihre Seite als Baum aus Widgets mit `mc_ui_add` und ändert sie über IDs. Der Baum bleibt klein: höchstens 64 Widgets je Seite (bis Gate-ABI 0.15: 48). Seit Gate-ABI 0.10 sind Listen Karten mit Zeilen und dünnen Linien; Text nach einem `\n` in einer Zeile ist eine kleinere zweite Zeile, `ui_set_value` an einer Zeile zeigt einen Zähler an ihrem Ende (0 blendet ihn aus), `ui_set_icon` setzt ein rundes Symbol (grauer Kreis) oder bis zu zwei Buchstaben (schwarzer Kreis, z. B. Initialen).

| Konstante | Wert | Was | Ereignis |
| --- | --- | --- | --- |
| `MC_UI_TEXT` | 1 | umbrochener Text | |
| `MC_UI_HEADING` | 2 | große Überschrift | |
| `MC_UI_BUTTON` | 3 | Pillen-Button | `CLICK` |
| `MC_UI_SWITCH` | 4 | Text mit Schalter, Wert 0/1 | `CHANGE` |
| `MC_UI_LIST` | 5 | Container für Zeilen (ab 0.10 eine Karte) | |
| `MC_UI_LIST_ITEM` | 6 | Zeile, nur in einer Liste | `CLICK` |
| `MC_UI_PROGRESS` | 7 | Balken, Wert 0 bis 100 | |
| `MC_UI_SLIDER` | 8 | Regler, Wert 0 bis 100 | `CHANGE` beim Loslassen |
| `MC_UI_BIG` | 9 | sehr großer Text, z. B. eine Uhr | |
| `MC_UI_INPUT` | 10 | einzeiliges Eingabefeld mit der OS-Tastatur; Text = Platzhalter | `CHANGE` (Wert = Länge) beim Bestätigen |
| `MC_UI_PAGE` | 11 | Lesetext, füllt den Rest der Seite, zeigt nur ganze Zeilen (ab 0.4) | `CLICK`, Wert = x in Prozent |
| `MC_UI_CARD` | 12 | Papierkarte mit schwarzer Kontur, hält andere Widgets, keine Karten (ab 0.10) | |
| `MC_UI_BUBBLE` | 13 | Sprechblase: Wert 0 empfangen (links, grau), 1 eigen (rechts, schwarz); Text nach `\n` ist die Zeile darunter | `CLICK` |
| `MC_UI_CHOICE` | 14 | eine von mehreren Optionen, Text `a\|b\|c`, Wert = Auswahl | `CHANGE` mit Index |
| `MC_UI_CHIPS` | 15 | runde Buttons, die umbrechen, Text `a\|b\|c` | `CLICK`, Wert = Index |
| `MC_UI_DIVIDER` | 16 | Linie mit kleinem zentriertem Text (darf leer sein) | |
| `MC_UI_IMAGE` | 17 | Bild, zentriert: `moos` (eingebaut, Seitenbreite); ab 0.21 auch `asset:NAME` (`.mci` aus dem Paket), `file:NAME` (`.mci` im Datenordner, Recht `SD`) oder leer (mit `ui_set_image` füllen) | |
| `MC_UI_QR` | 18 | QR-Code des Textes (ein Link zum Teilen), 240 px; `ui_set_text` ändert ihn | |
| `MC_UI_TEXTAREA` | 19 | mehrzeiliges Eingabefeld mit der OS-Tastatur; Text = Platzhalter (ab 0.20) | `CHANGE` (Wert = Länge) beim Bestätigen |
| `MC_UI_TABS` | 20 | Tab-Leiste in Seitenbreite, Text `a\|b\|c`, Wert = offener Tab (ab 0.21) | `CHANGE` mit Index |

Besonderheiten:

- `MC_UI_PAGE`: `ui_get_value` liefert die Zahl der gezeigten Bytes (gleicher Zeilenumbruch wie LVGL); `ui_set_value` wählt die Schriftgröße (0 = 20 px, 1 = 28 px), leert dabei den Text, der danach neu gesetzt werden muss.
- `MC_UI_INPUT`: höchstens 80 Zeichen (`MC_UI_INPUT_MAX_CHARS`). Der Puffer für `ui_get_text` braucht `MC_UI_INPUT_BUF` = 241 Byte (3 Byte je Zeichen plus NUL).
- `MC_UI_TEXTAREA`: höchstens 500 Zeichen (`MC_UI_TEXTAREA_MAX_CHARS`), Puffer `MC_UI_TEXTAREA_BUF` = 1501 Byte. Der Text bricht um; das Feld wächst mit dem Text bis fünf Zeilen und scrollt danach innen. Sonst wie `MC_UI_INPUT` (`ui_set_text`, `ui_get_text`, OK-Taste bestätigt); die Tastatur setzt keine Zeilenumbrüche.
- `MC_UI_IMAGE`: Das Gate lädt die `.mci`-Datei selbst (Kopf „MCI2“, Breite und Höhe als 16 Bit, dann die Zeilen mit 2 Bit je Pixel), große Bilder brauchen also keinen Speicher der App. Höchstens 448 × 800 Pixel (`MC_IMAGE_MAX_W`/`_H`). Die Shell hält das Bild als L8 im LVGL-Heap und gibt es mit dem Widget frei. Mit leerem Text und `mc_ui_set_image` zeigt das Widget selbst gezeichnete Pixel wie beim Canvas. `.mci`-Dateien erzeugt `tools/mci.py` im SDK aus PNG oder PGM, siehe [SDK-Referenz](SDK-Referenz#bilder-ab-021).
- `MC_UI_TABS`: arbeitet wie `MC_UI_CHOICE`; ein Tipp sendet `CHANGE` mit dem Index, die App zeigt danach die Widgets des Tabs darunter.
- Der Widget-Satz v1 ist damit vollständig. Leere Listen bleiben unsichtbar.

Die Ereignisse `FOREGROUND`, `BACKGROUND`, `QUIT` und (Canvas) `TAP` kommen aus der Shell, siehe [Gate-und-Capabilities](Gate-und-Capabilities).

## Tastatur

Tippt der Nutzer in ein Eingabefeld, blendet die Shell eine Bildschirmtastatur (280 px hoch) ein und verkleinert die App-Seite entsprechend.

- Das Layout kommt aus dem Tastaturdienst: ab Werk deutsche **QWERTZ**-Belegung mit ü, ö, ä und ß oder englisches US-QWERTY, weitere aus dem Store. Mit mehreren aktiven Layouts wechselt die Tastaturtaste (⌨) zwischen ihnen, siehe [Tastaturen](Tastaturen).
- Die Umschalttaste gilt für einen Buchstaben, `1#` wechselt auf die Ebene mit Ziffern und Zeichen, eine Extra-Taste auf Sonderbuchstaben, die Rücktaste löscht, das Häkchen bestätigt.
- Kein Cursor-Blinken und keine Pop-ups auf den Tasten: Beides würde zusätzliche Refreshs kosten.

![Notizen mit Tastatur](images/05-notizen-tastatur.png)

## Mitteilungen

Apps mit dem Recht `NOTIFY` senden Mitteilungen (`mc_notify`). Der Dienst hält die letzten 16, jede mit App, Text (bis 95 Zeichen) und Zeitpunkt. Sie erscheinen als Karten auf dem Startbildschirm, als Zähler an der App und an der Glocke in der Statusleiste. Die Uhr-App meldet Wecker und Timer im eigenen Namen. Die MeshCore-App lässt neue Nachrichten und neue Kontakte als Mitteilung erscheinen.

## Wecker-Hinweis

Klingelt ein Wecker oder Timer, legt die Shell einen schwarzen Hinweis über alles (Glocke, Text, „Zum Beenden tippen“). Darunter steht eine helle Schaltfläche „Schlummern, 10 min“. Sie hält das Klingeln an; nach 10 Minuten klingelt es mit demselben Text erneut, auch aus dem Ruhezustand. Antippen an anderer Stelle beendet das Klingeln, sonst endet es nach 60 Sekunden. Eine kurze Gerätetaste schlummert ebenfalls. Ein Schlummern lässt sich nicht vorzeitig abbrechen; tippe das nächste Klingeln weg. Solange es schlummert, zeigen die Uhrkarte und die Pille des Ruhebildschirms „Schlummert bis 19:05“. Der Hinweis weckt das Gerät auch aus dem Ruhezustand, siehe [Energie](Energie).

![Timer klingelt](images/45-timer-klingelt.png)

![Klingeln mit Schlummern](images/83-klingeln-mit-schlummern.png)

![Startbildschirm mit „Schlummert bis …“](images/84-startbildschirm-schlummert.png)

## Ruhebildschirm

Vor dem Schlafen baut die Shell einen Ruhebildschirm: Datum, Uhrzeit (120 px), eine Pille mit der Zahl ungelesener Mitteilungen, eine Pille mit dem nächsten Wecker, der Akku („Akku 64 %, lädt“), das Moos unten und der Hinweis „Tippen zum Aufwecken“. Er erscheint mit einem Voll-Refresh und bleibt ohne Strom auf dem E-Paper stehen. Zeigt eine App ein Canvas, bleibt das Canvas statt des Ruhebildschirms stehen (siehe [40C3-Namebadge](40C3-Namebadge)). Nach dem Aufwecken kehrt der alte Bildschirm zurück.

![Ruhebildschirm](images/44-ruhezustand.png)

## Ausschalten

„Ausschalten“ in den Einstellungen (zweimal tippen) zeigt auf dem Bildschirm „Ausgeschaltet“ mit dem Hinweis auf die Ein-Taste, bevor das Board abschaltet. Das Bild bleibt auf dem E-Paper. Bleibt das Gerät an (USB-Strom), verschwindet der Hinweis wieder. Mehr dazu unter [Energie](Energie).

## Einstellungen

Die App „Einstellungen“ ist eine eingebaute App mit Karten für:

| Karte | Inhalt |
| --- | --- |
| Anzeige | Frontlicht an/aus, Helligkeit, „Bildschirm auffrischen“ (Voll-Refresh, gegen Schlieren); ab Mosscode 0.37 der Schalter „Scharfe Schrift (Test)“, siehe [Display-und-E-Paper](Display-und-E-Paper) |
| Datum und Uhrzeit | ab Mosscode 0.37: Uhr stellen. Eingabe `24.12.2026 18:30`, `2026-12-24 18:30` oder nur `18:30` (behält das Datum, geht nur bei schon gestellter Uhr). Das OS rechnet den Wochentag selbst aus, prüft die Monatslängen und erlaubt die Jahre 2025 bis 2099. Auf dem Gerät schreibt es die Zeit in die RTC RX8130 und liest sie beim Start wieder; im Simulator verschiebt Stellen die Uhr gegenüber der PC-Uhr |
| Energie | „Ruhezustand nach“ (1/2/5/15 min oder nie), „Jetzt in den Ruhezustand“, „Ausschalten“, Akku |
| Funk | Frequenz, Bandbreite, SF, Sendeleistung, Statistik, Voreinstellungen, eigene Werte `MHz kHz SF`, Sendeleistung 22/17/14/10 dBm |
| Tastatur | Liste der Layouts; ein Tipp schaltet ein Layout an oder aus (mindestens eines bleibt an) |
| Sprache | Liste der installierten Sprachen mit Häkchen an der aktiven, Hinweis „Weitere Sprachen gibt es im Store.“ |
| WLAN und Updates | ab Mosscode 0.38: eigene Seite mit WLAN-Schalter, Status, Netzsuche, Passwort, „Netz vergessen“ und der Karte „System-Update“, siehe [Netz-und-Updates](Netz-und-Updates) |
| Apps | Entwicklermodus |
| Info | OS-Version und Gate-ABI, Laufzeit, Zahl der Apps, Mitteilungen |

![Einstellungen](images/41-einstellungen-frontlicht.png)
![Funk-Einstellungen](images/42-einstellungen-funk.png)

## Weitere eingebaute Apps

Die **Uhr** zeigt Zeit (auf Wunsch mit Sekunden, was den Refresh-Planer sichtbar macht), Timer (1/5/10/30 min, zeigt die Endzeit statt herunterzuzählen) und bis zu vier Wecker. Ein Tipp auf einen Wecker öffnet in der Weckerkarte einen Editor: große Uhrzeit, Schalter „Eingeschaltet“, Zeile „Klingelt: Mo–Fr“, Tageschips Mo bis So (gewählte Tage mit Haken), Voreinstellungen „Täglich“, „Mo–Fr“, „Wochenende“ und „Einmalig“, ein Feld „Andere Uhrzeit, z. B. 6:45“ sowie „Wecker löschen“ und „Fertig“. Die Liste zeigt die Tage, etwa „6:45 / Mo–Fr · an“.

![Wecker bearbeiten](images/81-wecker-bearbeiten.png)

![Weckerliste](images/82-wecker-liste.png)

 **Notizen** speichert eine kurze Liste, antippen hakt ab. **Hallo** ist die Beispiel-App. Die Übersicht steht unter [Apps](Apps).

![Uhr](images/02-uhr.png)
