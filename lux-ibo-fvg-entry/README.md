# Lux-IBO FVG Entry

**Status: in Planung – noch nicht gebaut.** Eigener Indikator, unabhängig von Ibo IFVG-CISD.

Basis ist der LuxAlgo-Indikator „Fair Value Gap Absorption Indicator“. Sein Code bleibt **unverändert**, darunter kommt unsere Erweiterung: bei jeder neuen FVG ein **Einstiegsplan** mit Limit-Order, Stop-Loss und Take-Profit, dazu Alarme, Trend-Filter und eine Tabelle mit Statistik und Lot-Rechner.

- **Markt / Zeiteinheit:** Gold, M5 bis M15 (Tests: M15 am besten)
- **Lizenz:** Der Lux-Code steht unter CC BY-NC-SA 4.0 – nicht verkaufen, „© LuxAlgo“ bleibt im Code, unsere Erweiterung steht unter derselben Lizenz.
- **Tests:** [`tests.md`](tests.md)

## Planung

| Nr. | Punkt | Stand |
|---|---|---|
| 1 | **Limit:** einstellbar Kante oder Mitte der FVG (Test: Kante besser) | entschieden (08.12.2026) |
| 2 | **SL** unter der FVG-Kerze + 0,05 × ATR(14): mittlere Kerze (K2) oder erste Kerze (K1)? Test 1: mit Kante gleich (M5) oder K2 besser (M10, M15) | Test gemacht, Entscheidung offen |
| 3 | **TP:** nächstes Hoch (Short: Tief), mindestens 2:1 | entschieden |
| 4 | **Ungültig:** neue FVG, FVG ganz gefüllt / Schluss darunter, TP vor Füllung, 2 Stunden ohne Füllung | entschieden |
| 5 | **Alarme:** Plan, Limit gefüllt, ungültig | entschieden |
| 6 | **Trend-Filter:** Test 1: H4 klar am besten, M15/H1 schlechter als ohne Filter | Test gemacht, Entscheidung offen |
| 7 | **Tabelle** mit Statistik und Lot-Rechner (wie IFVG) | entschieden |

**Vorschlag nach Test 1–3** (noch zu bestätigen): Chart **M15**, Trend-Filter **H4 + Tag in dieselbe Richtung** (in beiden Hälften stabil, nach Kosten +88 R in ≈ 310 Tagen, 0,44 R pro Trade, Rückgang 19 R), TP am nächsten Swing (mindestens 2:1), Limit an der Kante (Mitte wählbar), SL unter der mittleren Kerze (K1 wählbar).

## Nächster Test (in Besprechung, noch nicht testen): HTF-FVG + Einstieg auf M2–M5

Idee (Ibo, 08.12.2026): FVG vom höheren Zeitrahmen (**M15 oder H1**) als Zone, Einstieg auf **M2 bis M5**, Trend-Filter **M15 / H1 / H2 / H4** – beste Kombination finden. Einstieg in der Zone, drei Auslöser:

1. **Strukturbruch** auf M2/M5 (Schluss über dem Hoch der letzten Kerzen, Short spiegelverkehrt)
2. **IFVG + CISD** auf M2/M5 wie in Ibo IFVG-CISD 1.6 (gegenläufige LTF-FVG wird invertiert, Schluss über der Eröffnung der mittleren Kerze)
3. **Neue LTF-FVG** in Trendrichtung bildet sich innerhalb der HTF-FVG

Rahmenbedingungen: offen, siehe Fragen im Chat. Erst testen, wenn Ibo „testen“ sagt.
