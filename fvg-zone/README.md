# Ibo FVG-Zone

Fortsetzung im Trend: **HTF-FVG (H1/H4) als Zone, Einstieg auf kleinem Zeitrahmen** (Mitte-Strategie) – das Gegenstück zum IFVG-CISD (Umkehr). Getestet auf Gold (Pine Script v6).
**Status: in Test** (Gold) · aktuelle Version **1.0**

| Datei | Wofür |
|---|---|
| [`ibo-fvg-zone-1.0.pine`](ibo-fvg-zone-1.0.pine) | **Der Indikator** (in TradingView „Ibo FVG-Zone 1.0“) |
| [`tests.md`](tests.md) | alle Tests, Entstehung und Planungsnotizen |

## Ibo FVG-Zone 1.0

Ein Indikator für großen und kleinen Zeitrahmen (Auto):

| Chart | Zonen | Trend (Auto) | Bruch-Fenster |
|---|---|---|---|
| M1 – M15 | H1 + H4 | Tag | 60 Minuten |
| ab H1 | H4 | Tag + Woche | 5 Kerzen |
| alle | Tag | – | nur Anzeige + Alarme |

Regeln: FVG ≥ 0,5 × ATR in Trendrichtung · gültig 12 Zonen-Kerzen · Mitte (50 %) berührt → ungültig · Einstieg beim Bruch (Schluss über Hoch / unter Tief des Bruch-Fensters): sofort **oder** Limit am Bruch-Niveau (6 Kerzen) · SL hinter dem Extrem seit Berührung (+ 0,1 × ATR) · TP RR 3 (einstellbar) · ein Trade pro Zone, keine Sperre bei mehreren Trades (Hinweis in der Tabelle).

Anzeige: dünne Linien ohne Füllung (grün Long, rot Short, Tag dicker), Mitte gestrichelt, Zonen gegen den Trend grau, Einstieg mit Dreieck + Entry/SL/TP/Limit-Linien, Ergebnis-Label (Markt / Limit), Preisschilder, Tabelle (Status, Trend, Zone, Trade, Statistik, Markt-Hinweis).

Alarme (einzeln schaltbar): 1 Neue Zone · 2 Preis in der Zone · 3 Einstieg jetzt · 4 Limit am Bruch setzen · 5 Zone ungültig · 6 Ergebnis.

Prüfung der fertigen Version (Gold, Standard Auto, RR 3, vor Kosten):

| Chart | Daten | Einstiege | Markt TP / SL | Markt | Limit gefüllt / verpasst | Limit TP / SL | Limit |
|---|---|---|---|---|---|---|---|
| M10 (H1 + H4, Tag) | 205 Tage | 34 | 16 / 18 | **+30 R** | 32 / 2 | 16 / 16 | **+32 R** |
| H1 (H4, Tag + Woche) | 4 Jahre | 39 | 19 / 20 | **+37 R** | 33 / 6 | 15 / 18 | **+27 R** |

**Hinweis:** nur auf Gold positiv; GER40 nur beobachten; andere Märkte ±0 oder negativ. Wenige Trades (≈ 1,5 pro Woche auf M10/M15), ohne Kosten getestet – erst beobachten bzw. klein traden.

## Versionen

| Version | Änderung |
|---|---|
| 1.0 | Erste Version: H1/H4-Zonen (Auto), Tages-Zonen als Info, Mitte-Filter, Bruch-Einstieg (Markt oder Limit), RR 3, 6 Alarme, Statistik in der Tabelle. |

Offene Ideen (Mitte-Regel per Schlusskurs, Gegen-Trend-Einstiege): [`../fuer-spaeter.md`](../fuer-spaeter.md)
