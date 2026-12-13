# Ibo IFVG-CISD HTF – Versionen und Details

[← zurück zur Übersicht](README.md)

## Ibo IFVG-CISD HTF 1.0

Datei: `ibo-ifvg-cisd-htf-1.0.pine` · Basis 1.4.2 · Charts H1, H2, H4 · 24 Einstellungen

**Was gleich bleibt wie 1.4.2**
- Signal: Inversion einer FVG + CISD, aggressiver Einstieg auf Schluss der Signal-Kerze (zuschaltbar), konservativer Einstieg per Limit an der IFVG.
- SL unter/über der Bewegung, TP am nächsten Swing, Mindest-RR.
- Alarme: Plan (Limit setzen), nahe am Limit, gefüllt / ungültig, aggressiver Einstieg.
- Label (blau = läuft, grün/rot = Ergebnis, grau = gegen den Trend), Tabelle, Preisschilder rechts.

**Was neu bzw. anders ist**

| Punkt | HTF 1.0 |
|---|---|
| Profile | Auto: H1, H2, H4 (oder manuell) |
| Trend-Filter (Auswahl) | H2, H4, Tag, Woche |
| Trend-Filter Standard (Auto) | **H1-Chart → Tag · H2-Chart → Tag · H4-Chart → Woche** (Test) |
| Tabelle Trend | H1 · H2 · H4 · T · W |
| Pivot Trend | 5 (auch auf der Woche) |
| **Struktur BOS / CHoCH** | Strukturbrüche des **Chart-Zeitrahmens** (Pivot 5) als dünne gestrichelte Linie mit „BOS“ / „CHoCH“, grün nach oben, rot nach unten, letzte 20, **an/aus schaltbar**. Nur zum Anschauen – die Signale filtert der höhere Trend-Filter. |
| Limit gültig | nach Kerzen: H1 12 · H2 8 · H4 6 |
| Sweep / Premium-Discount | nach Kerzen: 20 / 50 |
| ★-Bestätigungen | Sweep, Premium/Discount, Displacement, BPR (keine Killzone) · Note A = 3–4 ★, B = 2 ★, C = 0–1 ★ |
| Wochenend-Lücke | FVGs über die Wochenend-Lücke zählen nicht |
| Laufzeit der Trades | höchstens 2 Wochen, danach Auswertung zum Schlusskurs |
| Lila Rahmen | Linienart einstellbar (durchgehend / gestrichelt / **gepunktet**), Stärke 1–3 |
| Datenfenster | zusätzlich Long und Short getrennt, Zeitende |
| Weggelassen | Killzones, Lot-Rechner |
