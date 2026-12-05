# Meshtastic

Meshtastic läuft als Alternative zu MeshCore auf demselben Funkmodul: Der Dienst `mc_mtastic` betreibt einen Knoten im Meshtastic-Netz und die eingebaute App „Meshtastic“ bedient ihn; diese Seite beschreibt Wechsel, Funktionen, Protokoll und Grenzen.

> **Stand:** Alles läuft im Simulator (zwei Knoten über simulierten Funk, ein Echo-Partner) und gegen einen im Host-Test nachgebauten zweiten Knoten. Der LoRa-Treiber ist auf dem Gerät **ungeprüft**, und der Dienst wurde noch nicht mit echten Meshtastic-Geräten oder der Meshtastic-App getestet.

*Meshtastic® ist eine eingetragene Marke der Meshtastic LLC. Mosscode ist ein unabhängiges Projekt: Der Client-Teil ist eine eigene Umsetzung in C und keine Portierung der Meshtastic-Firmware.*

![Chats](images/63-meshtastic-chats.png)

## Zwischen MeshCore und Meshtastic wechseln

Es läuft immer nur **ein** Funknetz. Meshtastic ist ab Werk **nicht** installiert.

- **Zu Meshtastic:** im Store unter „Eingebaut“ „Meshtastic“ installieren. Das entfernt MeshCore; dessen Daten bleiben erhalten.
- **Zurück zu MeshCore:** MeshCore im Store installieren; das entfernt Meshtastic (auch dessen Daten bleiben).
- Läuft die andere Funk-App noch im Vordergrund oder im Hintergrund, verweigert der Store den Wechsel mit „Die App läuft gerade“.

Der Mechanismus ist derselbe wie bei anderen optionalen eingebauten Apps, siehe [Apps](Apps) und [Store-und-Spores](Store-und-Spores). Die MeshCore-Seite steht unter [MeshCore](MeshCore).

![Meshtastic im Store](images/61-meshtastic-im-store.png)
![Startbildschirm mit Meshtastic](images/62-startbildschirm-mit-meshtastic.png)

## Aufbau

| Teil | Aufgabe |
| --- | --- |
| `mc_crypto` (L0) | AES-128/256 mit CTR und CCM neu, X25519 aus Monocypher (schon vorhanden) |
| `mc_radio` (L3) | Besitzer des Funks; `mc_radio_use()` lässt Meshtastic den Funk setzen, ohne die gespeicherten MeshCore-Einstellungen zu ändern |
| `mc_mtastic` (L3, C) | der Meshtastic-Knoten: Identität, Knoten, Kanäle, Nachrichten, Weiterleiten |
| App „Meshtastic“ (L6) | Bedienung; Repo [meshtastic-app](https://github.com/mosscode-os/meshtastic-app), eingebunden als Submodul `apps/app_meshtastic`, Lizenz MIT |

Der Dienst läuft im OS, nicht in der App. Die App `os.mosscode.meshtastic` (Version 0.2.0) braucht `LORA_RX`, `LORA_TX` und `SD`. Solange Meshtastic den Funk besitzt, zeigt die Einstellungen-App „Den Funk stellt gerade die Meshtastic-App ein“, und das Ändern der Funkeinstellungen dort schlägt fehl (`MC_ERR_INVALID_STATE`, siehe [Gate-und-Capabilities](Gate-und-Capabilities)).

## Was die App kann

- **Chats:** Kanäle zuerst, dann Direktchats nach der neuesten Nachricht, Zähler ungelesener Nachrichten, Filter „nur ungelesene“.
- **Chat:** Tages- und „Ungelesen“-Trenner, Schnellnachrichten, Entwürfe, Zustand unter jeder eigenen Nachricht.
- **Nachricht:** Absender, Signal, Verschlüsselung, Zustand mit Grund; im Kanal oder direkt antworten, erneut senden, löschen.
- **Knoten:** Filter (alle, Favoriten, online, mit Schlüssel), Sortierung (zuletzt gehört, Name, Entfernung), Suche nach Name oder `!id`.
- **Knotendetails:** Signal, Gerät, Akku, Position mit Entfernung und Richtung, Fingerabdruck des Schlüssels, Favorit, stumm, ignorieren, Traceroute, Knoteninfo und Position anfordern, schreiben, vergessen.
- **Kanal:** Schlüsselart, umbenennen, Mitteilungen (alle, nur Erwähnungen, keine), QR-Code und Link, Verlauf löschen, entfernen.
- **Kanal hinzufügen:** neu mit Zufallsschlüssel, aus einem Link oder aus `clipboard.txt`.
- **Suche** über alle Nachrichten.
- **Eingabe:** Nachrichten tippst du in einem mehrzeiligen Textfeld. Eine Meshtastic-Nachricht fasst höchstens 200 Byte; ein längerer Text wird mit einem Hinweis zurückgehalten, statt abgeschnitten zu werden.
- **Einstellungen:** Namen, Voreinstellung (eigene Seite mit Erklärung), Weiterleiten, Sprünge, eigene Position, automatische Knoteninfo, Sendezeit der letzten Stunde, Schnellnachrichten.

![Öffentlicher Kanal](images/64-meshtastic-kanal.png)
![Knoten](images/65-meshtastic-knoten.png)
![Knotendetails mit Traceroute](images/66-meshtastic-traceroute.png)

## Funk und Voreinstellungen

Unterstützt ist die Region **EU_868** (869,4 bis 869,65 MHz, 10 % Sendezeit, 27 dBm). Voreinstellungen: LongSlow, LongMod, LongFast (Standard), MediumSlow, MediumFast, ShortSlow, ShortFast. Die Frequenz wählt der Dienst wie die Firmware: Hash des Namens des Hauptkanals (leer = Name der Voreinstellung) modulo Zahl der Plätze im Band; LongFast liegt auf 869,525 MHz. Sync-Word `0x2B` (MeshCore und private Netze: `0x12`), Präambel 16. Der simulierte Funk trennt Pakete nach Bandbreite und Sync-Word, wie es echte Empfänger tun.

![Voreinstellungen](images/71-meshtastic-voreinstellungen.png)
![Einstellungen](images/70-meshtastic-einstellungen.png)

## Kanäle und Schlüssel

Es gibt vier Plätze; Platz 0 ist der Hauptkanal (Standard: Name leer, Schlüssel `AQ==`, der bekannte Standardschlüssel). Neue Kanäle bekommen einen zufälligen 256-Bit-Schlüssel. Kanalpakete sind mit AES-CTR verschlüsselt.

Teilen geht als QR-Code oder als Link `https://meshtastic.org/e/#…`; die Meshtastic-App auf dem Handy kann ihn übernehmen. Einen Link aus der Meshtastic-App übernimmt Mosscode, indem man ihn in `clipboard.txt` auf der SD-Karte legt und in „Kanal hinzufügen“ einliest (siehe [Dateien-und-SD-Karte](Dateien-und-SD-Karte)). Übernommen werden nur die Kanäle, nicht die Funkeinstellungen.

![Neuer Kanal mit QR-Code](images/69-meshtastic-neuer-kanal-qr.png)

## Direktnachrichten, Bestätigungen, Weiterleiten

- **Direktnachrichten** gehen nur mit PKI (X25519, Ende-zu-Ende verschlüsselt): Die Meshtastic-Firmware verwirft Text-DMs ohne PKI. Kennt der Dienst den Schlüssel des Empfängers nicht, fragt er die Knoteninfo an und meldet vorerst `MC_ERR_NOT_FOUND`. Ein neuer Schlüssel für einen bekannten Knoten wird nicht übernommen, erst nach „Vergessen“.
- **Zustände:** „gesendet“, dann bei einer DM „zugestellt“ (ACK des Empfängers) oder bei einer Kanalnachricht „weitergegeben“ (jemand hat sie weitergesendet, ein implizites ACK), sonst „nicht zugestellt“ mit Grund. Höchstens 3 Sendungen.
- **Weiterleiten:** Der Knoten arbeitet als Rolle CLIENT und gibt Pakete anderer weiter (abschaltbar, dann CLIENT_MUTE). Duplikate merkt er sich 10 Minuten; über 90 % der Sendezeit leitet er nicht mehr weiter.
- **Traceroute:** Hin- und Rückweg mit SNR je Sprung, unbekannte Sprünge als `?`, Zeitlimit 60 s.
- **Bekanntmachen:** Knoteninfo 5 s nach dem Start, dann alle 3 Stunden (einstellbar 1, 3, 6, 12 Stunden oder aus).

![Verschlüsselter Direktchat](images/67-meshtastic-direktchat.png)
![Nachrichtendetails](images/68-meshtastic-nachricht.png)

## Privatsphäre

- Die **Knotennummer** ist zufällig (die Firmware nimmt die MAC-Adresse), Kollisionen löst das Netz.
- Die **Position** gibt es nur von Hand (kein GPS) und nur, wenn „Position mitsenden“ an ist; ihre Genauigkeit bestimmt, was man einträgt.
- Direktnachrichten sind Ende-zu-Ende verschlüsselt; Kanalnachrichten kann lesen, wer den Kanalschlüssel hat. Der Standardschlüssel des Hauptkanals ist öffentlich bekannt.

## Was wo liegt

| Daten | Ort |
| --- | --- |
| Identität, Einstellungen, Kanäle | Einstellungen (NVS) |
| Knoten (bis 80) und Nachrichten (bis 200) | PSRAM, gesichert auf der SD-Karte unter `/sd/mtastic/` (`nodes.bin`, `log.bin`) |

Ohne SD-Karte leben Knoten und Nachrichten nur bis zum Neustart. Ab Mosscode 0.37 darf die Karte im Betrieb gewechselt werden: Kam sie erst nach dem Start, führt das OS die gespeicherten Nachrichten und Knoten mit denen seit dem Start zusammen (ältere zuerst, gespeicherte bekommen neue Nummern); war sie schon beim Start da, wird nur nachgeschrieben (siehe [Dateien-und-SD-Karte](Dateien-und-SD-Karte)). Entfernen ohne „Daten behalten“ löscht alles (siehe [Store-und-Spores](Store-und-Spores)).

## Für App-Entwickler

Die Meshtastic-Funktionen im Gate (`mc_gate_mt_*`, ab Gate-ABI 0.18) gibt es nur für C-Apps; Lesen braucht `LORA_RX`, alles andere `LORA_TX`. Siehe [Gate-und-Capabilities](Gate-und-Capabilities). Neu für alle Apps ist das Feld `managed` in `mc_radio_t` ([SDK-Referenz](SDK-Referenz)).

## Testen

- **Host-Tests** (siehe [CI-und-Tests](CI-und-Tests)): `test_crypto` (AES, CTR, CCM, X25519), `test_mtastic_wire` (ein echtes PKI-Paket aus der Test-Suite der Meshtastic-Firmware, Kanal-Hash von LongFast, Protobuf, Links) und `test_mtastic_service` (der Dienst gegen einen im Test nachgebauten zweiten Knoten).
- **Simulator:** Der Partner `mc_mt_echo` und die Demo-Bilder 61 bis 71, siehe [Simulator](Simulator).

## Grenzen und offene Punkte

- Nur Region EU_868; weitere Regionen fehlen (die Hardware ist für 868 MHz).
- Admin-Nachrichten, Store & Forward, Wegpunkte, Emoji-Reaktionen und Telemetrie anderer Sensoren werden nicht ausgewertet.
- Eigene Direktnachrichten gehen immer als Flut (`next_hop` wird nicht gelernt).
- Die Kanalbelegung misst der Dienst nicht.
- **Offen:** Test am Gerät mit echten Meshtastic-Knoten und der Meshtastic-App, geplant am 40C3 (siehe [Roadmap-und-Status](Roadmap-und-Status)): Mitlesen im LongFast-Kanal, DM an ein Handy, Kanal-Link per QR-Code, Traceroute über fremde Router.
