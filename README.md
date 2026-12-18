# Dante Control Dissector für Wireshark

Ein Lua-Plugin für Wireshark/tshark, das den **Steuerverkehr von Dante-Geräten**
lesbar macht — gedacht für Broadcast-/AV-over-IP-Netze (AES67, ST 2110, NMOS).

Es benennt die Befehle in der Paketliste und dekodiert die bekannten Felder im
Detailbaum, statt nur „UDP" anzuzeigen.

Abgedeckte Protokolle:

- **ARC** (UDP 4440) — Befehle und Abfragen: Flows anlegen und löschen, Kanäle
  empfangen, Abos, Geräte-Einstellungen.
- **ConMon** (UDP 8700 / 8702 / 8708) — Einstellungen, Statusmeldungen,
  Heartbeat: Clock-Status, AES67-Modus, Hersteller/Modell.

## Was es zeigt

- **Paketliste:** Klartext statt „UDP", z. B.
  `Create AES67 TX flow — flow 2: TX channel 1+2 -> 239.69.1.10:5004`
  oder `OK: Read device settings — AES67 on, range 239.66.x.x, RTP port 5004`.
- **Detailbaum:** jedes bekannte Feld benannt — Befehl, Laufnummer, Status,
  Flow-ID, Kanäle, Quelle/Ziel, Port, Multicast-Adresse, Latenz, Sample-Rate,
  Clock-Status (PTP) usw.
- **Ehrlich bei Unsicherheit:** Deutungen, die zu allen Mitschnitten passen,
  aber nicht bewiesen sind, tragen ein `?`. Bytes, die niemand erklärt hat,
  stehen als „not decoded" da.

## Installation

Die Datei `dante_control.lua` in den Wireshark-Ordner **„Personal Lua Plugins"**
kopieren:

- **macOS / Linux:** `~/.local/lib/wireshark/plugins/`
- **Windows:** `%APPDATA%\Wireshark\plugins\`

Den genauen Pfad zeigt Wireshark unter
**Help → About Wireshark → Folders → „Personal Lua Plugins"**.

Danach Wireshark neu starten oder die Plugins neu laden (Ctrl+Shift+L bzw.
Cmd+Shift+L).

## Anzeigefilter

- `dante_arc` — alle ARC-Pakete (Port 4440)
- `dante_cm` — alle ConMon-Pakete (Einstellungen/Status)
- `dante_arc.opcode == 0x2601` — nur „Create AES67 TX flow"
- `dante_arc.refused` — vom Gerät abgelehnte Befehle

## Herkunft und Grenzen

Das Protokoll ist nicht offiziell dokumentiert. Die Feldkarten hier stammen aus
eigenen Netzwerk-Mitschnitten; Befehls-, Einstellungs- und Protokollnamen, die
sich dabei nicht sicher belegen liessen, sind aus dem offenen Projekt
[netaudio](https://github.com/chris-ritsen/network-audio-controller) übernommen,
das die ARC-/ConMon-Opcodes dokumentiert.

**Dante** ist eine Marke von **Audinate**. Dieses Projekt ist unabhängig, nicht
von Audinate geprüft und nicht von Audinate unterstützt. Neue Firmware kann das
Protokoll jederzeit ändern — im Zweifel mit den eigenen Geräten gegenprüfen.

## Lizenz

MIT — siehe [LICENSE](LICENSE).

Teil der [MoIP Tools](https://gemini2350.github.io/moip-tools/) von
[Simplexity](https://simplexity.ch).
