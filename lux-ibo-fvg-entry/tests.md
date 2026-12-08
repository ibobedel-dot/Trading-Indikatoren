# Lux-IBO FVG Entry – Tests

## Test 1: SL-Kerze, Einstieg und Trend-Filter (Stand 08.12.2026)

Testskript „Lux-IBO Test (SL + Trend)“ (privat in TradingView, danach löschen). Gold (PEPPERSTONE:XAUUSD), **vor Kosten**, ganze geladene Historie.

**Regeln im Test**
- FVG genau wie LuxAlgo „Fair Value Gap Absorption“ (Breite > 0,5 × ATR(144), keine Gap-Kerzen), immer nur die neueste FVG.
- Limit an der FVG-**Kante** (Long: Oberkante) oder in der **Mitte** (50 %).
- SL 0,05 × ATR(14) unter dem Tief der **mittleren** Kerze (K2, die große Kerze), der **ersten** Kerze (K1) oder der tieferen von beiden (Short spiegelverkehrt).
- TP = nächstes ungebrochenes Swing-Hoch (Pivot 20), **mindestens 2:1** (liegt es näher, dann 2:1).
- Limit ungültig: neue FVG, TP vor Füllung oder 2 Stunden ohne Füllung. Kerze mit SL und TP = SL.
- Trend-Filter: Strukturbruch (wie IFVG) auf M15, H1 oder H4; nur Trades in Trendrichtung.

Zahlen: Trades (gefüllt) · Trefferquote · R gesamt · R pro Trade. „tiefste“ ist fast immer gleich K1 und deshalb weggelassen.

**M5 (≈ 107 Tage)** – Ø SL: Kante K2 6,9 $ · K1 10,2 $ · Mitte K2 4,5 $ · K1 7,9 $

| Einstieg | SL | Trend aus | M15 | H1 | **H4** |
|---|---|---|---|---|---|
| Kante | K2 mittlere | 783 · 24 % · +80 R · +0,10 | 402 · +1 R · 0,00 | 386 · +12 R · +0,03 | **396 · 26 % · +88 R · +0,22** |
| Kante | K1 erste | 794 · 28 % · +81 R · +0,10 | 411 · +11 R · +0,03 | 395 · +11 R · +0,03 | **404 · 32 % · +90 R · +0,22** |
| Mitte | K2 mittlere | 643 · 18 % · +51 R · +0,08 | 321 · +6 R | 314 · −37 R | 316 · 19 % · +37 R · +0,12 |
| Mitte | K1 erste | 667 · 25 % · +91 R · +0,14 | 339 · +22 R | 332 · −3 R | 335 · 28 % · +59 R · +0,18 |

**M10 (≈ 205 Tage)** – Ø SL: Kante K2 10,5 $ · K1 15,0 $ · Mitte K2 6,8 $ · K1 11,3 $

| Einstieg | SL | Trend aus | M15 | H1 | **H4** |
|---|---|---|---|---|---|
| Kante | K2 mittlere | 716 · 25 % · +57 R · +0,08 | 385 · +25 R | 351 · +27 R | **358 · 28 % · +72 R · +0,20** |
| Kante | K1 erste | 725 · 28 % · +61 R · +0,08 | 391 · +20 R | 357 · +20 R | 365 · 31 % · +63 R · +0,17 |
| Mitte | K2 mittlere | 555 · 16 % · +4 R · +0,01 | 288 · −1 R | 266 · −20 R | 269 · 18 % · +42 R · +0,15 |
| Mitte | K1 erste | 577 · 22 % · +27 R · +0,05 | 306 · 0 R | 284 · −10 R | 285 · 24 % · +26 R · +0,09 |

**M15 (≈ 310 Tage)** – Ø SL: Kante K2 15,9 $ · K1 22,8 $ · Mitte K2 10,8 $ · K1 17,9 $

| Einstieg | SL | Trend aus | M15 | H1 | **H4** |
|---|---|---|---|---|---|
| Kante | K2 mittlere | 686 · 24 % · +66 R · +0,10 | 443 · +24 R | 355 · +23 R | **339 · 27 % · +90 R · +0,27** |
| Kante | K1 erste | 687 · 28 % · +49 R · +0,07 | 444 · 0 R | 355 · −7 R | 340 · 31 % · +63 R · +0,18 |
| Mitte | K2 mittlere | 499 · 16 % · +1 R · 0,00 | 323 · −29 R | 260 · −39 R | 242 · 18 % · +40 R · +0,17 |
| Mitte | K1 erste | 508 · 22 % · +21 R · +0,04 | 330 · −23 R | 267 · −37 R | 247 · 24 % · +16 R · +0,07 |

**Ergebnis**
- **Trend-Filter: H4** ist auf allen drei Zeitrahmen klar am besten (≈ doppelt so viel R pro Trade wie ohne Filter, halb so viele Trades). M15 und H1 sind schlechter als gar kein Filter.
- **Einstieg: Kante** ist fast überall besser als Mitte (Mitte wird seltener gefüllt und trifft seltener).
- **SL:** Mit Kante bringen K2 (mittlere Kerze) und K1 (erste Kerze) auf M5 gleich viel, auf M10 und M15 ist K2 besser. K1 hat die höhere Trefferquote (≈ 31 % statt 27 %), aber einen ≈ 45 % größeren SL. Mit Mitte ist K1 besser.
- Trefferquote niedrig (≈ 25–32 %), weil der TP im Schnitt bei ≈ 3 R liegt – lange Verlustserien sind normal.
- Kosten: bei Gold ≈ 0,3–0,4 $ Spread + Kommission je Trade. Auf M5 (SL ≈ 7 $) kostet das ≈ 0,05 R pro Trade, auf M15 (≈ 16 $) ≈ 0,02 R.
- Vorsicht: vereinfachter Test (Lux löscht die FVG auch bei Gap-Kerzen – hier nicht), nur Gold, vor Kosten.

## Test 2: M15-FVGs mit übergeordnetem Trend-Filter, **nach Kosten** (Stand 08.12.2026)

Testskript „Lux-IBO Test 2 (M15 + HTF-Trend)“ (privat, danach löschen). Gold M15, ≈ 310 Tage. Limit an der Kante, SL unter der mittleren Kerze (K2) + 0,05 × ATR(14), sonst wie Test 1. **Kosten 0,30 $ je Trade abgezogen** (Spread + Kommission). „Rückgang“ = größter Verlust vom letzten Hoch (R), „Serie“ = längste Verlustserie.

**Rund um die Uhr**

| TP | Trend | Trades | Treffer | **R netto** | pro Trade | Rückgang | Serie |
|---|---|---|---|---|---|---|---|
| Swing ≥ 2:1 | aus | 686 | 24 % | +48,5 | +0,07 | 52,6 | 26 |
| Swing ≥ 2:1 | H1 | 355 | 25 % | +14,0 | +0,04 | 40,0 | 19 |
| Swing ≥ 2:1 | H4 | 339 | 27 % | +81,5 | +0,24 | 35,5 | 12 |
| Swing ≥ 2:1 | Tag | 336 | 26 % | +68,2 | +0,20 | 26,4 | 17 |
| **Swing ≥ 2:1** | **H4 + Tag** | **202** | **30 %** | **+88,2** | **+0,44** | **18,7** | **11** |
| Swing ≥ 2:1 | H1 + H4 | 212 | 28 % | +32,6 | +0,15 | 32,4 | 16 |
| fest 2:1 | aus | 649 | 34 % | −2,2 | 0,00 | 46,1 | 21 |
| fest 2:1 | H4 | 320 | 39 % | +49,8 | +0,16 | 19,4 | 12 |
| fest 2:1 | H4 + Tag | 192 | 41 % | +40,1 | +0,21 | 12,4 | 11 |
| fest 3:1 | H4 | 342 | 29 % | +49,1 | +0,14 | 28,6 | 15 |
| fest 3:1 | H4 + Tag | 204 | 32 % | +50,7 | +0,25 | 18,8 | 14 |

(fest 2:1 / 3:1 mit H1, Tag, H1 + H4: zwischen −27 und +23 R, alle schlechter als H4 + Tag.)

**Nur Signale 08:00–22:00 Wien**

| TP | Trend | Trades | Treffer | **R netto** | pro Trade | Rückgang | Serie |
|---|---|---|---|---|---|---|---|
| Swing ≥ 2:1 | H4 | 208 | 28 % | +67,0 | +0,32 | 24,0 | 11 |
| **Swing ≥ 2:1** | **H4 + Tag** | **121** | **31 %** | **+66,1** | **+0,55** | **12,5** | **10** |
| fest 2:1 | H4 + Tag | 116 | 40 % | +19,1 | +0,16 | 10,2 | 10 |
| fest 3:1 | H4 + Tag | 122 | 32 % | +30,9 | +0,25 | 10,7 | 8 |

**Ergebnis**
- **Bester Filter: H4 und Tag in dieselbe Richtung.** Gegenüber „ohne Filter“: knapp ein Drittel der Trades, fast doppelt so viel R netto, Rückgang 19 statt 53 R.
- **TP am nächsten Swing (mindestens 2:1) schlägt festes 2:1 und 3:1** deutlich.
- H1 als Filter ist auch hier schwach.
- Nur 08–22 Uhr: pro Trade besser (+0,55 R), aber insgesamt weniger (+66 statt +88 R) – auch die Nacht-FVGs bringen Gewinn.
- ≈ 0,65 Trades pro Tag (≈ 14 im Monat) mit H4 + Tag rund um die Uhr.
- Vorsicht: H4 + Tag wurde aus 6 Filtern als bester gewählt – Blick im Nachhinein. Nur Gold, eine Phase von ≈ 10 Monaten. Prüfung auf zwei Hälften: siehe Test 3.

## Test 3: zwei Hälften (Stand 08.12.2026)

Wie Test 2 (M15, nach Kosten, rund um die Uhr), Zeitraum geteilt am **06.07.2026**: 1. Hälfte ≈ Februar bis Anfang Juli, 2. Hälfte ≈ Juli bis Dezember.

| TP | Trend | 1. Hälfte | 2. Hälfte |
|---|---|---|---|
| Swing ≥ 2:1 | aus | 344 · 23 % · −0,3 R · 0,00 · Rückgang 39 R | 342 · 25 % · +48,8 R · +0,14 · Rückgang 53 R |
| Swing ≥ 2:1 | H1 | 174 · +19,2 R · +0,11 | 181 · −5,2 R · −0,03 |
| Swing ≥ 2:1 | H4 | 166 · 28 % · +50,7 R · +0,31 · Rückgang 19 R | 173 · 27 % · +30,8 R · +0,18 · Rückgang 36 R |
| Swing ≥ 2:1 | Tag | 165 · +25,2 R · +0,15 | 171 · +43,0 R · +0,25 |
| **Swing ≥ 2:1** | **H4 + Tag** | **102 · 30 % · +50,1 R · +0,49 · Rückgang 11 R · Serie 11** | **100 · 30 % · +38,1 R · +0,38 · Rückgang 19 R · Serie 9** |
| Swing ≥ 2:1 | H1 + H4 | 99 · +37,1 R · +0,37 | 113 · −4,5 R · −0,04 |
| fest 2:1 | H4 + Tag | 98 · 40 % · +16,9 R · +0,17 | 94 · 43 % · +23,2 R · +0,25 |
| fest 3:1 | H4 + Tag | 102 · 30 % · +19,8 R · +0,19 | 102 · 33 % · +30,9 R · +0,30 |

**Ergebnis**
- **H4 + Tag mit Swing-TP hält in beiden Hälften:** +50 R und +38 R, je etwa 100 Trades, Trefferquote beide 30 %, Rückgang 11 bzw. 19 R. Die beste Variante in der 1. Hälfte und die zweitbeste in der 2. Hälfte.
- Ohne Filter: 1. Hälfte ±0, 2. Hälfte +49 R – der Gewinn ohne Filter hängt an einer Phase.
- H1 und H1 + H4 drehen von Plus auf Minus → nicht stabil.
- H4 allein und Tag allein sind in beiden Hälften im Plus, aber schwächer als H4 + Tag.
- → **Vorschlag für den Indikator:** M15, Trend-Filter H4 + Tag (beide in dieselbe Richtung), TP am nächsten Swing (mindestens 2:1), Limit an der Kante, SL unter der mittleren Kerze.

## Test 4: Ideen gegen zu viele Verluste (Stand 08.12.2026)

Basis = Test 3 (M15, H4 + Tag, Limit Kante, SL mittlere Kerze, TP Swing ≥ 2:1, nach Kosten 0,30 $). Je Idee eine Änderung, beide Hälften getrennt (Teilung 06.07.2026). „Treffer“ = Trade mit Gewinn nach Kosten (ein Break-even-Ausstieg zählt wegen der Kosten als kleiner Verlust).

| Idee | 1. Hälfte | 2. Hälfte | **gesamt** | Treffer | längste Verlustserie | Rückgang |
|---|---|---|---|---|---|---|
| Basis | 102 · +50,1 R | 100 · +38,1 R | **+88,2 R** | 30 % | 11 / 9 | 11 / 19 R |
| TP fest 1:1 | 80 · +8,3 R | 79 · +14,8 R | +23,1 R | **58 %** | **3 / 3** | 6 / 4 R |
| TP fest 1,5:1 | 95 · +13,0 R | 91 · +21,3 R | +34,3 R | 48 % | 7 / 4 | 11 / 5 R |
| Break-even ab 1R | 102 · +26,1 R | 100 · +31,8 R | +57,9 R | 22 % | 13 / 15 | 9 / 14 R |
| **50 % bei 1R, Rest Break-even** | 102 · +19,0 R | 100 · +19,8 R | **+38,8 R** | **55 %** | **4 / 3** | **6 / 10 R** |
| FVG ≥ 1,0 × ATR | 36 · −0,6 R | 20 · −2,3 R | −2,9 R | 30 % | 6 / 6 | – |
| Sweep davor (10 Kerzen) | 34 · +35,2 R | 37 · +10,9 R | +46,1 R | 31 % | 9 / 7 | 9 / 7 R |
| nur Killzone London / NY AM | 24 · +13,1 R | 31 · +7,0 R | +20,1 R | 36 % | 6 / 6 | 6 / 8 R |
| Discount / Premium (≈ 1 Tag) | 32 · +14,1 R | 22 · +25,5 R | +39,6 R | 26 % | 9 / 8 | 9 / 8 R |
| Displacement (mittlere Kerze ≥ 1 ATR) | 82 · +24,7 R | 71 · +22,2 R | +46,9 R | 29 % | 9 / 7 | 9 / 11 R |
| Sweep + Discount/Premium | 16 · +20,9 R | 15 · +8,2 R | +29,2 R | 29 % | 5 / 7 | 5 / 7 R |

**Ergebnis**
- **Weniger Verluste geht nur über einen näheren Gewinn.** „50 % bei 1R, Rest auf Break-even“ hebt die Trefferquote von 30 % auf 55 %, die längste Verlustserie sinkt von 11 auf 4, der Rückgang auf 6–10 R – dafür etwa die Hälfte des Gewinns (+39 statt +88 R). In beiden Hälften fast gleich (+19 / +20 R).
- TP fest 1:1: 58 % Treffer, nie mehr als 3 Verluste in Folge, aber nur +23 R.
- Reiner Break-even ohne Teilgewinn macht es schlechter (mehr kleine Verluste, weniger Gewinn).
- Zusatz-Filter (Sweep, Killzone, Discount/Premium) verbessern R pro Trade, lassen aber zu wenige Trades übrig (15–37 je Hälfte) und schwanken zwischen den Hälften. Größere FVGs (≥ 1 ATR) sind schlechter.
- Displacement: gleich gut pro Trade, ein Viertel weniger Trades – kein klarer Vorteil.
