# Energie

Der Power-Dienst (`mc_power`, L3) schickt das Gerät nach Untätigkeit in den Ruhezustand, weckt es wieder auf, liest den Akku und schaltet auf Wunsch ab; diese Seite beschreibt Ruhezustand, Aufwecken, Akku, „lädt“, Frontlicht und Ausschalten.

> Alles auf dieser Seite, das auf dem Gerät läuft (Light Sleep, Aufwecken, Akku, Ausschalten, Frontlicht), ist **ungeprüft**: Die Treiber sind nach der M5Stack-Dokumentation und der Firmware Launcher geschrieben, aber noch nicht auf echter Hardware getestet. Der Simulator spielt alles nach.

## Ruhezustand

| Eigenschaft | Wert |
| --- | --- |
| Auslöser | Untätigkeit oder Wunsch des Nutzers („Jetzt in den Ruhezustand“, `power_sleep` mit Recht `SYSTEM`) |
| Standard-Wartezeit | 120 s (`MC_POWER_DEFAULT_IDLE_S`) |
| Auswahl in den Einstellungen | 1, 2, 5 oder 15 min, oder nie; gespeichert; über das Gate bis höchstens 24 h (0 = nie) |
| Aktivität | jeder Druck auf den Bildschirm startet die Wartezeit neu |
| Während ein Wecker klingelt | schläft das Gerät nicht ein; eine kurze Gerätetaste schlummert den Wecker, statt das Gerät schlafen zu legen |

Ablauf beim Einschlafen:

1. Die Shell blendet die Tastatur aus und baut den [Ruhebildschirm](Oberflaeche-und-Shell) (Uhrzeit, Datum, Mitteilungen, nächster Wecker, Akku). Er erscheint mit einem Voll-Refresh; der Dienst wartet bis zu 10 s, bis das Panel fertig ist. Das E-Paper hält das Bild ohne Strom.
2. Das Frontlicht geht aus, der gespeicherte Zustand bleibt.
3. Das Board schläft. Auf dem Gerät ist das **Light Sleep** des ESP32-S3: RAM, PSRAM und das E-Paper-Bild bleiben erhalten, alle Tasks stehen still, auch Hintergrund-Apps. Ob Hintergrund-Apps wie MeshCore das Gerät künftig wach halten oder periodisch wecken dürfen, soll erst nach Strommessungen entschieden werden.
4. Light Sleep statt Deep Sleep: Apps laufen nach dem Aufwecken ohne Neustart weiter.

## Aufwecken

| Quelle | Wie |
| --- | --- |
| Berührung | der Touch-Controller FT6336 meldet im Ruhezustand eine Berührung über seinen INT-Pin (GPIO 4, low-aktiv) |
| Tasten | beide Tasten (GPIO 2 und 3, low-aktiv, interne Pull-ups) |
| Wecker, Timer | der Power-Dienst schläft höchstens bis zum nächsten Alarm (mindestens 500 ms); der Wecker klingelt, zeigt seinen Hinweis und der Summer piept; dasselbe gilt für das Ende eines Schlummerns (10 min) |

Nach dem Aufwecken zeigt die Shell den vorherigen Bildschirm wieder (Voll-Refresh) und aktualisiert Uhr und Akku. Damit der weckende Tipp nichts auf der Seite darunter auslöst, ignoriert der Display-Dienst die Berührung, die schon besteht oder in den ersten 300 ms beginnt, bis der Finger sich hebt.

Die Annahmen zum Aufwecken (Pegel, Pull-ups, Verhalten des Touch-Controllers im Modus „Monitor“) stammen aus Schaltplan und Datenblatt und stehen auf der Prüfliste.

Wecker- und Power-Dienst fragen denselben fälligen Alarm nicht mehr gegeneinander ab: Ein ausstehender Alarm bleibt sichtbar, und der Power-Dienst prüft ihn vor und nach dem Schlafen, damit er nicht über einen schon fälligen Alarm hinwegschläft. Weckzeiten folgen der Sommerzeit der Zeitzone, siehe [SDK-Referenz](SDK-Referenz). Beides ist nur auf dem Host getestet; das Verhalten auf dem Gerät ist offen.

## Akku

- Die Akkuspannung liest der Treiber des Power-ICs M5PM1.
- Der Dienst rechnet daraus mit einer typischen Li-Ion-Kurve den Ladestand in Prozent (3300 mV = 0 %, 3700 mV = 15 %, 3800 mV = 40 %, 3900 mV = 60 %, 4000 mV = 78 %, 4100 mV = 90 %, 4200 mV = 100 %, dazwischen linear). Die Kurve ist ein Näherungswert; der Vergleich mit einer Messung am Netzteil steht auf der Checkliste.
- Die Statusleiste zeigt Symbol und Prozent und liest den Akku einmal pro Minute. Die Einstellungen zeigen zusätzlich die Spannung (z. B. „Akku: 64 % (3,92 V)“).
- Apps lesen den Akku über `power_info` (frei, kein Recht nötig): Prozent, Millivolt, „lädt“ und die Wartezeit.

## „lädt“

Am Akku lädt das Gerät nie. Hängt es am USB-Strom (die Stromquelle des M5PM1 ist 5VIN), fragt Mosscode ab 0.38.2 den Lader IP2316: Der IO-Expander schaltet ihn kurz an den I2C-Bus (PYG11), Register `0xC7` Bit 7 heißt „lädt“ (laut M5Unified: `0x82` lädt, `0x45` voll, `0x00` aus). Antwortet er nicht, gilt wie bis 0.38.1 „am USB = lädt“. Die Statusleiste zeigt dann das Lade-Symbol, der Ruhebildschirm „Akku 64 %, lädt“. Das ist **ungeprüft**.

## Frontlicht

- Der Dienst `mc_frontlight` hält Zustand (an/aus) und Helligkeit (1 bis 100 %), speichert beides und reicht es an ein Backend weiter.
- Auf dem Gerät erzeugt der M5PM1 das Signal: PWM 0 an PM1-GPIO 3 mit **5 kHz**. Die Helligkeit läuft durch **Gamma 2**: Der Wert 0 bis 255 wird quadriert und als 12-Bit-Tastgrad gesetzt, damit gleiche Reglerschritte gleichmäßig wirken und niedrige Stufen brauchbar bleiben. Das entspricht M5GFX und der Firmware Launcher.
- Im Ruhezustand und beim Ausschalten ist das Licht aus, ohne den gespeicherten Zustand zu ändern. Beim Aufwecken kommt es zurück.
- Im Simulator erscheint das Frontlicht als warmer Schimmer über dem Bild (siehe das Bild unten).
- Apps brauchen das Recht `FRONTLIGHT`.

![Startbildschirm mit Frontlicht (Simulator)](images/43-startbildschirm-mit-frontlicht.png)

## Ausschalten

Einstellungen → „Ausschalten“, zweimal tippen (erst „Ausschalten?“, dann bestätigen), oder eine der beiden Tasten 2 Sekunden halten. Ein kurzer Druck auf eine Taste schickt das Gerät in den Ruhezustand; der Druck, der es aufweckt, zählt dabei nicht mit (auch nicht als langer). Zeigt eine App gerade ihr eigenes Bild (Canvas, z. B. das Namensschild), bleibt dieses Bild beim Ausschalten stehen: ein Voll-Refresh für saubere Graustufen, kein „Ausgeschaltet“ darüber. Ablauf sonst:

1. Die Shell zeigt „Ausgeschaltet“ mit dem Hinweis „Zum Einschalten die Ein-Taste drücken“. Das Bild bleibt auf dem E-Paper.
2. Das Frontlicht geht aus, der Treiber schaltet den M5PM1 ab (`power_off`).
3. Am Akku geht das Gerät aus; die Ein-Taste startet es wieder.
4. Am USB-Strom bleibt das Gerät an. Nach 3 s liefert `mc_power_off` `MC_ERR_INVALID_STATE`, die Shell nimmt den Hinweis weg, und die Einstellungen sagen „Am USB-Strom bleibt das Gerät an“.

Über das Gate gibt es `power_off` ab Gate-ABI 0.13 nur für C-Apps mit dem Recht `SYSTEM`.

## Weitere Einstellungen des Power-ICs

Beim Start setzt der Treiber des M5PM1 das, was die Firmware Launcher auf dem PaperMono auch tut: den 3,3-V-LDO halten (sonst geht das Gerät nach dem Loslassen der Ein-Taste aus), den Watchdog abschalten, Laden und DC-DC/LDO einschalten, den I2C-Schlaf abschalten (auch beim M5IOE1). Siehe [Hardware-PaperMono](Hardware-PaperMono).

## WLAN

Ab Mosscode 0.38 läuft WLAN mit Modem-Sleep; ab Werk ist es aus (siehe [Netz-und-Updates](Netz-und-Updates)). Der Stromverbrauch ist noch nicht gemessen.

## Offen

- Stromaufnahme im Ruhezustand und im Betrieb messen; danach entscheiden, ob MeshCore im Ruhezustand weiterläuft und wie die Akku-Strategie aussieht.
- Stromaufnahme von NFC messen: Das Feld ist nur beim Suchen an; während der Kartenemulation verhindert der Dienst den Ruhezustand ([NFC](NFC)).
- Quoten und Akku-Strategie legt das Projekt erst nach Messungen fest.
