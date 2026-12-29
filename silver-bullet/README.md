# Ibo Silver Bullet

Silver Bullet (ICT) auf **Gold M15** mit H4-Trend – **nur zum Ansehen der Signale im Chart**.
**Status: nicht bestätigt, nicht für echtes Geld** · aktuelle Version **1.0**

| Datei | Wofür |
|---|---|
| [`ibo-silver-bullet-1.0.pine`](ibo-silver-bullet-1.0.pine) | **Der Indikator** (in TradingView „Ibo Silver Bullet 1.0“) |

## Warum nur zum Ansehen

Die Regel hat die Schlussprüfung vor 2019 nicht bestanden (netto, 0,375 $ Kosten je Trade):

| Gold M15, netto | Trades | Ergebnis |
|---|---|---|
| 2019–2026 (TradingView) | 481 | +106 R (fast nur Longs) |
| 2012–2018 (cTrader-Nachbau) | 332 | −15 R |

Die Longs, die ab 2019 den Gewinn brachten, lagen vor 2019 bei −22 R. Der Vorteil kam sehr wahrscheinlich vom starken Goldanstieg und nicht von der Regel.

## Regeln (gleich wie der Test, Variante s5)

1. Zeitfenster: M15-Kerzen mit Eröffnung 10:00–10:59 New Yorker Zeit (meist 16:00–17:00 Wiener Zeit).
2. FVG nach Kerzenschluss: bullisch = Tief > Hoch vor 2 Kerzen, bärisch = Hoch < Tief vor 2 Kerzen. Nur die **erste** bullische und die **erste** bärische FVG im Fenster zählen.
3. H4-Trend aus der letzten abgeschlossenen H4-Kerze (Schluss über/unter dem letzten Pivot 3/3), kein Blick in die Zukunft. Long nur im Long-Trend, Short nur im Short-Trend.
4. Einstieg zum Schluss der FVG-Kerze. SL am tiefsten Tief / höchsten Hoch der letzten 12 Kerzen. Risiko mindestens 2 $.
5. TP = 2R. SL bleibt stehen, kein Break-even. Nur ein Trade gleichzeitig. SL und TP in derselben Kerze zählt als SL.

## Anzeige

- **Blau** „SB Long“ / „SB Short“ = alle Regeln erfüllt, so im Test gezählt. Nach dem Ende ✓ / ✗ mit R netto. Tooltip: Einstieg, SL, TP, Risiko, Kosten.
- **Grau** „⚠“ = erste FVG im Fenster, aber gegen den H4-Trend, Risiko unter 2 $ oder schon ein Trade offen. Kein Alarm, nicht gezählt.
- Linien für Einstieg (blau), SL (rot), TP (grün). Zeitfenster leicht blau hinterlegt.
- Tabelle: Status, H4-Trend, offener Trade, Signale, R netto (≈ % bei deinem Risiko), R pro Signal, Drawdown, Long/Short, Testzahlen. Die Tabelle zählt nur die Kerzen, die der Chart geladen hat (auf M15 etwa ab Februar 2026).

## Einstellungen

Graue Signale · Linien · Zeitfenster einfärben · Tabelle · Risiko pro Trade in % (nur Tabelle, Standard 0,5) · Alarme (Standard **aus**).
Alarme eingeschaltet: höchstens 2 pro Signal (Signal, Ergebnis), Bedingung „Any alert() function call“.

## Prüfung 1.0 (29.12.2026, Gold M15, netto)

| Zeitraum | Indikator | Test (Original-Logik) |
|---|---|---|
| ab erstem Trade im Chart (04.02.2026) bis 27.12.2026 | 67 Trades, +19,2 R | 66 Trades, +17,2 R |
| ganzes Jahr 2026 | – (Chart reicht nicht bis Januar) | 72 Trades, +26,2 R |

Der eine Trade Unterschied kommt vom Anfang der Chart-Daten: Der Indikator weiß nichts von einem Trade, der davor schon offen war, und nimmt deshalb ein Signal mehr. Danach sind die Regeln gleich.
