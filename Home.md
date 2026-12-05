# Mosscode

> [!WARNING]
> **Noch nie auf echter Hardware getestet.** Mosscode lief bisher nur im Simulator auf dem PC und in Host-Tests. Die Treiber für das M5Stack PaperMono (E-Paper, Touch, LoRa, NFC, Energie) liefen noch auf keinem echten Gerät; die Inbetriebnahme beginnt Mitte Dezember 2026. Flashen kann fehlschlagen oder das Gerät in einen Zustand bringen, der eine Wiederherstellung braucht. Nutzung auf eigene Gefahr.

Mosscode ist ein eigenes Betriebssystem für das M5Stack PaperMono (ESP32-S3, 3,97"-E-Paper mit 480 × 800 Pixeln, LoRa-Funk mit SX1262): ein fester Kern mit Diensten, MeshCore (oder alternativ Meshtastic) als eingebaute App und weitere Apps als WebAssembly aus dem Store „Spores“.

![Startbildschirm im Simulator](images/01-startbildschirm.png)

## Auf einen Blick

| | |
| --- | --- |
| Gerät | M5Stack PaperMono: ESP32-S3, 16 MB Flash, 8 MB PSRAM, E-Paper (SSD1677), Touch, LoRa (SX1262), microSD |
| Sprachen | Deutsch und Englisch eingebaut, weitere als Sprachpakete aus dem Store, siehe [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) |
| Sprache, Basis | C (C++ nur für MeshCore), ESP-IDF 5.5, LVGL 9.6, WAMR 2.4.6 |
| Aufbau | sieben Schichten L0 bis L6, Apps sprechen nur mit dem [Gate](Gate-und-Capabilities) |
| Apps | eingebaute C-Apps und signierte WebAssembly-Apps von der SD-Karte, siehe [Apps](Apps) |
| Funk | MeshCore-Client ohne Telefon, siehe [MeshCore](MeshCore); alternativ Meshtastic, siehe [Meshtastic](Meshtastic) |
| NFC | Karten lesen, beschreiben und nachahmen, siehe [NFC](NFC) |
| Lizenz | OS ab 0.26.0 GPL-3.0-or-later mit Zusatzerlaubnis für Apps, siehe [Lizenzen](Lizenzen) |

## Stand

Mosscode ist in der Beta (Version `0.x`). Der Stand:

| Teil | Version |
| --- | --- |
| OS ([mosscode](https://github.com/mosscode-os/mosscode)) | 0.36.0 |
| Gate-ABI | 0.21 |
| SDK ([sdk](https://github.com/mosscode-os/sdk)) | 0.15.0 |
| Store-Katalog ([spores](https://github.com/mosscode-os/spores)) | vier Apps und zwei Sprachpakete und zwei Tastaturpakete (Französisch, Polnisch), ohne Versionsnummer |

Das OS läuft vollständig im Simulator am PC. Die Treiber für das Gerät sind geschrieben und bauen, sind aber **ungeprüft**: Sie wurden noch nicht auf echter Hardware getestet. Der Bring-up beginnt mit der Lieferung des Geräts (geplant ab 16.12.2026), die Checkliste steht unter [Hardware-PaperMono](Hardware-PaperMono). Details zum Stand: [Roadmap-und-Status](Roadmap-und-Status).

## Wo anfangen

| Ich will … | Seite |
| --- | --- |
| das Projekt bauen und im Simulator starten | [Erste-Schritte](Erste-Schritte) |
| verstehen, wie das OS aufgebaut ist | [Architektur](Architektur) |
| eine eigene App schreiben | [App-Entwicklung](App-Entwicklung), [SDK-Referenz](SDK-Referenz) |
| ein eigenes Bild auf den ganzen Bildschirm bringen | [Canvas-und-Assets](Canvas-und-Assets) |
| wissen, wie der Store und die Signatur funktionieren | [Store-und-Spores](Store-und-Spores) |
| die Sprache wechseln oder eine App übersetzen | [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen) |
| ein Tastaturlayout wählen oder bauen | [Tastaturen](Tastaturen) |
| Chat über LoRa nutzen | [MeshCore](MeshCore) oder [Meshtastic](Meshtastic) |
| NFC-Karten lesen, beschreiben oder nachahmen | [NFC](NFC) |
| zum Projekt beitragen | [Repos-und-Mitarbeit](Repos-und-Mitarbeit) |

## Alle Seiten

- Einstieg: [Erste-Schritte](Erste-Schritte), [Simulator](Simulator), [CI-und-Tests](CI-und-Tests)
- OS: [Architektur](Architektur), [Gate-und-Capabilities](Gate-und-Capabilities), [Oberflaeche-und-Shell](Oberflaeche-und-Shell), [Sprachen-und-Uebersetzungen](Sprachen-und-Uebersetzungen), [Tastaturen](Tastaturen), [Display-und-E-Paper](Display-und-E-Paper), [Energie](Energie), [Dateien-und-SD-Karte](Dateien-und-SD-Karte), [Hardware-PaperMono](Hardware-PaperMono)
- Apps: [Apps](Apps), [App-Entwicklung](App-Entwicklung), [SDK-Referenz](SDK-Referenz), [Canvas-und-Assets](Canvas-und-Assets), [Store-und-Spores](Store-und-Spores), [MeshCore](MeshCore), [Meshtastic](Meshtastic), [NFC](NFC), [40C3-Namebadge](40C3-Namebadge)
- Projekt: [Versionierung-und-Releases](Versionierung-und-Releases), [Lizenzen](Lizenzen), [Roadmap-und-Status](Roadmap-und-Status), [Repos-und-Mitarbeit](Repos-und-Mitarbeit)

## Name

Mosscode ist eine Anspielung auf Morsecode und Funk. Der Store heißt Spores, Apps sind Sporen, die Oberfläche trägt den Namen „Moospolster“.

Die Architektur folgt dem Vorbild von [Lichen OS](https://github.com/lvschouwen/lichenos-why2025-badge) (Schichtmodell, Gate, Capabilities); die Übernahme und die Abweichungen für E-Paper und ESP32-S3 beschreibt der Plan im Repo `mosscode`.
