# Sessions-Indikator (TJR-Style Sessions)

Zeichnet Hoch und Tief der Sessions **Asia** (rot), **London** (hellblau) und **New York AM** (orange) als Linien, die Beschriftung („Asia High“, „London Low“ …) wandert mit dem rechten Linienende. Zeiten in Wiener Zeit, mit „Carry“-Fenster nach jeder Session. Ab 1.1 zusätzlich der **Day Open**, ab 1.2 die **Zeitlinien**, ab 1.3 der **Weekly Open**, ab 1.4 sind die Session-Linien schaltbar.

| Datei | Version | Status |
|---|---|---|
| [`tjr-style-sessions-1.4.pine`](tjr-style-sessions-1.4.pine) | 1.4 – Session-Linien an/aus | **aktuell** |
| [`archiv/tjr-style-sessions-1.3.pine`](archiv/tjr-style-sessions-1.3.pine) | 1.3 – Weekly Open, Pine v6 | archiviert |
| [`archiv/tjr-style-sessions-1.2.pine`](archiv/tjr-style-sessions-1.2.pine) | 1.2 – Zeitlinien | archiviert |
| [`archiv/tjr-style-sessions-1.1.pine`](archiv/tjr-style-sessions-1.1.pine) | 1.1 – Day Open | archiviert |
| [`archiv/tjr-style-sessions-1.0.pine`](archiv/tjr-style-sessions-1.0.pine) | 1.0 – Ibos Stand vom 08.12.2026, unverändert übernommen (Pine v5) | archiviert |
| [`archiv/ibrahim-daily-time-lines.pine`](archiv/ibrahim-daily-time-lines.pine) | Ibos Indikator „Ibrahim - Daily Time Lines“ (Original, Pine v6), in 1.2 aufgegangen | archiviert |

## 1.4 (12.12.2026)

**Session Highs/Lows schaltbar**, neue Gruppe „Sessions“ ganz oben. Day Open, Weekly Open und Zeitlinien sind davon unabhängig.

| Einstellung (Gruppe „Sessions“) | Standard |
|---|---|
| Session Highs/Lows anzeigen | an |
| Asia / London / New York (einzeln) | alle an |
| Nur bis Timeframe (Minuten), 0 = immer | 60 (bis H1 sichtbar, ab H4 aus) |

In TradingView gespeichert als „TJR-Style Sessions 1.4“.

## 1.3 (12.12.2026)

**Weekly Open**, gebaut wie der Day Open: gelbe Linie auf der Eröffnung der ersten Kerze der Woche in der „Session Timezone“ (bei Gold Montag 00:00 Wien; nach Feiertagen die erste Kerze der Woche, z. B. Dienstag), läuft nach rechts, Beschriftung „Weekly Open“ am Linienende.

| Einstellung (Gruppe „Weekly Open“) | Auswahl | Standard |
|---|---|---|
| Weekly Open anzeigen | an / aus | an |
| Max. Linien | 1–52 | 8 (Wochen) |
| Linie verlängern (Stunden) | 1–336 | 120 (Mo–Fr) |
| Linienstärke | 1–6 | 2 |
| Schriftgröße | winzig / klein / normal | winzig |
| Farbe | frei | gelb |

Außerdem von Pine v5 auf **Pine v6** gehoben (keine Änderung am Verhalten nötig). Test Gold H1 (Pepperstone): Weekly Open jede Woche Montag 00:00 Wien, z. B. 07.12.2026 auf 3789,87.

## 1.2 (08.12.2026)

**Zeitlinien** (aus „Ibrahim - Daily Time Lines“, jetzt im Sessions-Indikator): fünf senkrechte Linien über den ganzen Chart, **nur für heute**, ohne Beschriftung. Zeitzone = „Session Timezone“ (Wien), keine eigene Zeitzonen-Auswahl mehr.

| Einstellung (Gruppe „Zeitlinien“) | Standard |
|---|---|
| Zeitlinien anzeigen | an |
| Linienstärke (1–5) | 4 |
| Transparenz (0–100) | 80 |
| Uhrzeit + Farbe je Zeile | 08:00 blau · 11:00 rot · 14:30 orange · 17:00 rot · 19:30 orange |

Test Gold M5 am 08.12.2026: 5 Linien heute, keine an früheren Tagen.

## 1.1 (08.12.2026)

**Day Open** (eigener Code, Idee wie „Open Lines“ von Nephew Sam): grüne Linie auf der Eröffnung der Kerze um 00:00 in der eingestellten „Session Timezone“ (Standard Europe/Vienna, Sommer-/Winterzeit automatisch), läuft nach rechts, Beschriftung „Day Open“ am Linienende.

| Einstellung (Gruppe „Day Open“) | Auswahl | Standard |
|---|---|---|
| Day Open anzeigen | an / aus | an |
| Stunde / Minute | 0–23 / 0–59 | 00:00 |
| Max. Linien | 1–100 | 10 |
| Linie verlängern (Stunden) | 1–168 | 24 |
| Linienstärke | 1–4 | 2 (wie die Session-Linien) |
| Schriftgröße | winzig / klein / normal | winzig |
| Farbe | frei | grün |

Session-Linien unverändert (ein Regler „Line Width“ für alle drei Sessions). Test Gold M5: Linie jeden Handelstag um 00:00 Wiener Zeit, z. B. 08.12.2026 auf 3778,63.
