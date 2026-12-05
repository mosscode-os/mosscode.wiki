# Netz und Updates

Ab Mosscode 0.38 (Gate-ABI 0.23) hat das Gerät WLAN: Der Dienst `mc_net` verbindet sich mit einem Netz, stellt die Uhr per NTP und lädt Dateien für Apps; der Dienst `mc_ota` spielt OS-Updates ein. Diese Seite beschreibt Einstellungen, Downloads, Katalog aus dem Netz und OS-Updates.

## WLAN in den Einstellungen

Einstellungen → Eintrag „WLAN und Updates“ öffnet eine eigene Seite:

| Element | Bedeutung |
| --- | --- |
| Schalter „WLAN“ | schaltet WLAN ein oder aus; ab Werk aus |
| Status | „verbunden“ mit Netzname, IP und Signal in dBm; „verbindet“; „falsches Passwort oder nicht erreichbar“; „aus“; „kein Netz gewählt“ |
| „Netze suchen“ | listet bis zu 8 Netze, das stärkste zuerst, jeweils mit oder ohne Passwort |
| Netz antippen | fragt das Passwort ab (WPA2: 8 bis 63 Zeichen; offene Netze ohne Passwort) und verbindet |
| „Netz vergessen“ | löscht das gespeicherte Netz |
| „Zurück zu den Einstellungen“ | zurück zur Einstellungen-Seite |

Ein Netz wird gespeichert (Einstellungen-Besitzer `os.net` im NVS) und nach dem Start wieder verbunden, wenn WLAN an ist. Ohne Verbindung versucht das Gerät es mit wachsendem Abstand erneut (bis 60 s). Nach der Verbindung stellt NTP (`pool.ntp.org`) die Uhr und damit auch die RTC.

Auf dem Gerät nutzt der Dienst das ESP-IDF-Wi-Fi mit Puffern im PSRAM und Modem-Sleep; HTTPS prüft mit dem Zertifikatsbündel von ESP-IDF. Im Simulator gibt es drei simulierte Netze: „Moos-WLAN“ (Passwort `moosmoos`), „Funkhaus“ (Passwort `kurzwelle`) und „Café Flechte“ (offen). Downloads macht der Simulator mit libcurl (`https`, `http`, `file`).

## Downloads für Apps

Apps laden über das Gate: `mc_gate_net_get` bzw. als WebAssembly-Import `mc_net_get(url, buf, size)` holt eine `https://`- oder `http://`-Adresse in den Speicher der App. Das braucht das Recht `NET`, der Aufruf blockiert bis zum Ende. Fehler: `MC_ERR_INVALID_STATE` ohne Verbindung, `MC_ERR_FULL` wenn die Datei zu groß ist, `MC_ERR_NOT_FOUND` bei 404. `mc_net_info` (frei) liefert Zustand, gespeichertes Netz, IP, Signal und ob die Zeit von NTP kam. Wer WLAN schaltet, Netze sucht, verbindet oder vergisst, braucht `SYSTEM` (`mc_net_set_enabled`, `mc_net_scan`, `mc_net_connect`, `mc_net_forget`). Einzelheiten stehen in der [SDK-Referenz](SDK-Referenz).

## Katalog aus dem Netz

In der Store-App lädt „Katalog aus dem Netz laden“ `index.json` und `index.json.sig` von der Katalog-Adresse (Standard `https://github.com/mosscode-os/spores/releases/latest/download`; im Simulator mit `--store-url`) auf die SD-Karte. Nur ein korrekt signierter und nicht älterer Katalog ersetzt den auf der Karte. Beim Installieren lädt der Store ein fehlendes Paket selbst herunter; Hash und Signatur werden wie bisher geprüft. Gate `mc_gate_store_refresh`, WebAssembly `mc_store_refresh` (Recht `INSTALL`). Mehr unter [Store-und-Spores](Store-und-Spores).

Der Katalog erscheint als Release im Repo [spores](https://github.com/mosscode-os/spores/releases); ohne Netz bleibt der Weg über die SD-Karte.

## OS-Updates per OTA

Der Dienst `mc_ota` aktualisiert das OS in den zwei OTA-Slots (je 4 MiB). Ein Release hat neben dem Firmware-Image zwei Dateien:

- `os.json` mit `{"version", "abi", "file" (Name des Images daneben) oder "url", "size", "sha256"}`
- `os.json.sig`: Ed25519-Signatur (Hex) über SHA-256 von `os.json`, mit dem Katalogschlüssel (derselbe Schlüssel wie für den Store-Katalog)

Beides erzeugt das Werkzeug `spore os KEY IMAGE VERSION [DIR]`; es prüft, dass `IMAGE` ein ESP32-App-Image ist. Die Standard-Adresse ist `https://github.com/mosscode-os/mosscode/releases/latest/download/os.json` (Simulator: `--ota-url`).

Ablauf in Einstellungen → „WLAN und Updates“ → Karte „System-Update“:

1. „Nach Updates suchen“: Angeboten wird nur eine neuere, korrekt signierte Version.
2. „Installieren“: Das Image wird in den anderen App-Slot geladen, SHA-256 wird beim Schreiben gerechnet. Nur wenn er stimmt, wird der Slot zum nächsten Start.
3. „Jetzt neu starten“.

**Rollback:** Das neue OS bestätigt sich nach einer Minute Laufzeit ohne Absturz. Stürzt es vorher ab, startet der Bootloader wieder das alte.

**Größe:** Das Image ist mit WLAN und TLS etwa 3,5 MB, die zwei Slots haben je 4 MiB (13 % frei).

Für Apps: Gate `mc_gate_ota_info/check/install/restart`, WebAssembly `mc_ota_*` (Recht `SYSTEM`), Struktur `mc_ota_t` 48 Byte. Im Simulator wird das Image nur geprüft; ein Neustart in ein anderes OS geht nicht.

Verwandte Seiten: [Gate-und-Capabilities](Gate-und-Capabilities), [Oberflaeche-und-Shell](Oberflaeche-und-Shell), [Simulator](Simulator), [Versionierung-und-Releases](Versionierung-und-Releases).
