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
