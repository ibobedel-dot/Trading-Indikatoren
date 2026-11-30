# Trading – Indikatoren

Eigene TradingView-Indikatoren (Pine Script v6) für Pepperstone-Märkte:
GER40, US500, NAS100, US30, XAUUSD, XAGUSD, SPOTCRUDE.

## Ibo IFVG-CISD 1.4.1 (verworfen – zu viele Regeln)

Datei: `indikatoren/ibo-ifvg-cisd-1.4.1.pine` · Basis 1.4 (ohne Statistik) · Zeitrahmen M2 und M5

**Neu gegenüber 1.4**
- **HTF-Filter** (Standard an): Daily-Richtung = Lage in der Daily-Range (letztes Daily-Swing-Hoch bis -Tief) → Discount nur Long, Premium nur Short
- **HTF-Zonen D/H4/H1:** Swing-Tief/-Hoch (± 0,3 × H1-ATR) oder offene FVG im Discount/Premium der Range ihres eigenen Zeitrahmens; das Signal passt, wenn das Tief/Hoch der M5-Bewegung die Zone erreicht hat
- **+1 ★**, wenn H4- und H1-Zone zusammenfallen; Zone steht im Label, im Alarm und in der Tabelle
- **Neuer Einstieg BOS + FVG-Rücklauf:** M5-Strukturbruch → aggressiv auf der Bruch-Kerze, konservativ Limit in der FVG des Bruchs (Label „BOS“)
- Nicht passende Signale grau ohne Alarm (oder ausgeblendet); Trend-Filter bleibt als Option, Standard **Aus**
- Tabelle: neue Zeilen „Daily“ und „Zone“; Zonen-Markierung optional (Standard aus)
- 24 Einstellungen

Erster Lauf Gold M5 (≈ 105 Tage, Gold im Abwärtstrend): 1.457 Signale (iFVG + BOS), davon 417 passend mit Alarm. Passende Signale −42,5 R, nicht passende +155,5 R (beide Einstiege, brutto).

## Ibo IFVG-CISD 1.5 + Strategie

Dateien: `indikatoren/ibo-ifvg-cisd-1.5.pine` (Indikator) · `indikatoren/ibo-ifvg-cisd-1.5-strategie.pine` (Strategietester)

**Neu gegenüber 1.4 – Statistik** (Signale und Alarme unverändert)
- Jeder Einstieg (aggressiv / Limit) zählt als Trade; Auswertung **netto** nach Spread, Kommission und Slippage (Auto-Werte = Schätzung, einstellbar)
- **Statistik-Tabelle** unten links, umschaltbar: *Übersicht* (Trades, Trefferquote, Ø Gewinn, Erwartung, Profit-Faktor, netto/brutto/Kosten in R, Max. Drawdown, Verlust-/Gewinnserie, Zeit unter Wasser, Haltedauer, Ergebnis und Drawdown in € und %, Endkapital, Limit-Quote, Zeit bis Füllung, 1./2. Hälfte, Monate im Plus) · *Aufschlüsselung* (Long/Short, Session, Wochentag, Note, Hälften) · *Monate*
- **Statistik für:** Alarm-Signale (Standard) / mit Trend / alle Signale
- **Geld:** Depot (Standard 3.300 €), Risiko pro Einstieg (Standard 0,5 %), fester Einsatz oder Zinseszins
- **Kapitalkurve** im Fenster unter dem Chart (alles andere bleibt im Preis-Chart)
- 30 Einstellungen
- **Strategie-Version:** gleiche Signale als echte Orders (Markt + Limit, SL/TP, Löschen der Limits), Spread über verschobene Order-Preise, Margin 5 % (1:20), Ergebnisse im Strategietester

**Watchlist-Vergleich M5** (Alarm-Signale, H1-Filter, netto, 0,5 % Risiko pro Einstieg, ≈ 105 Tage, Krypto ≈ 70 Tage)

| Markt | Trades | Treffer | R/Trade | Profit-Faktor | netto R | brutto R | Max. DD | Ergebnis |
|---|---|---|---|---|---|---|---|---|
| **XAUUSD** | 541 | 38,8 % | **+0,30** | **1,47** | **+161,7** | +175,5 | 15,5 % | **+2.668 €** |
| GER40 | 643 | 28,0 % | −0,10 | 0,87 | −64,8 | −25,2 | 47,7 % | −1.069 € |
| NAS100 | 658 | 24,6 % | −0,18 | 0,77 | −120,0 | −91,1 | 63,8 % | −1.981 € |
| US500 | 603 | 28,0 % | −0,22 | 0,73 | −131,3 | −72,0 | 68,4 % | −2.166 € |
| US30 | 669 | 27,5 % | −0,14 | 0,83 | −91,1 | −42,1 | 63,1 % | −1.503 € |
| XAGUSD | 562 | 25,1 % | −0,30 | 0,65 | −171,4 | −91,3 | 98,5 % | −2.828 € |
| SPOTCRUDE | 549 | 25,1 % | −0,30 | 0,65 | −164,2 | −98,3 | 84,7 % | −2.709 € |
| BTCUSDT.P | 811 | 27,9 % | −0,49 | 0,52 | −400,4 | −51,6 | > 100 % | −6.607 € |
| ETHUSDT.P | 672 | 26,3 % | −0,47 | 0,52 | −319,2 | −96,1 | > 100 % | −5.266 € |

XAUUSD **M2** (≈ 43 Tage): 319 Trades, 30,4 % Treffer, +0,32 R/Trade, Profit-Faktor 1,44, +100,8 R netto, Max. DD 9,5 %, +1.664 €.

**Wichtige Erkenntnisse**
- Nur **Gold** ist profitabel – alle anderen Märkte sind schon **brutto** negativ. Die Einstellungen sind auf Gold abgestimmt.
- Gold: Gewinn liegt stark in der **2. Hälfte** (M5: +27,9 R / +133,8 R, M2: +3,4 R / +97,4 R) → Ergebnis hängt an einer Marktphase.
- Strategietester Gold M5: 545 Trades, +2.201 € (+66,7 %), Profit-Faktor 1,41, Max. DD 15,3 % – passt zum Indikator. **Long Profit-Faktor 0,72 (−724 €), Short 2,03 (+2.925 €)** bei fallendem Gold (Buy & Hold −16 %).
- Kosten: Spread/Slippage kosten auf Gold M5 ≈ 14 R (0,03 R pro Trade).

**Langzeit-Test (Deep Backtest) Gold M5, 01.12.2025 – 14.08.2026 (vor dem Abwärtstrend)**

| | Trades | Treffer | Profit-Faktor | Ergebnis | Max. DD |
|---|---|---|---|---|---|
| Gesamt | 1.318 | 25,4 % | **0,78** | **−2.797 € (−85 %)** | 86 % |
| Long | 678 | 22,4 % | 0,57 | −2.943 € | |
| Short | 640 | 28,6 % | 1,03 | +146 € | |

→ **Kein stabiler Vorteil.** Der Gewinn der letzten ≈ 105 Tage kommt aus dem Gold-Abwärtstrend (Shorts mit dem Trend). In der Phase davor verliert das Setup deutlich. Nicht live handeln.

## Ibo IFVG-CISD 1.4 (aktuell – Hauptversion)

Entscheidung: 1.4 bleibt die Hauptversion. Der HTF-Abgleich (Daily-Richtung, Zonen auf H4/H1/D) erfolgt manuell im parallelen HTF-Chart. 1.5 (Statistik) wird erst übernommen, wenn 1.4 ausgereift ist.

**1.4 auf höheren Zeitrahmen (Strategietester, Gold, gleiche Signale, 0,5 % Risiko pro Einstieg, netto Spread)**

| Zeitrahmen | Zeitraum | Trades | Profit-Faktor | Ergebnis | Max. DD | Long / Short |
|---|---|---|---|---|---|---|
| M5 (Filter H1) | Dez 2025 – Aug 2026 | 1.318 | 0,78 | −2.797 € | 86 % | PF 0,57 / 1,03 |
| M15 (Filter H1) | Dez 2025 – Nov 2026 | 520 | 0,96 | −210 € | 24 % | PF 0,67 / 1,23 |
| H1 (Filter H4) | Dez 2025 – Nov 2026 | 128 | 1,98 | +1.039 € | 10,7 % | PF 1,08 / 2,62 |
| H1 (Filter H4) | Dez 2025 – Aug 2026 | 65 | 1,06 | +37 € | 9,1 % | PF 0,40 / 1,61 |

→ H1 verliert in der schwierigen Phase nicht (≈ ±0), gewinnt im Abwärtstrend und hat den kleinsten Drawdown – aber wenige Trades (≈ 2–3 pro Woche) und schwache Longs. M15 bringt nichts.

Datei: `indikatoren/ibo-ifvg-cisd-1.4.pine` · Zeitrahmen: M2 und M5 · in TradingView unter „Meine Skripte“

**Neu gegenüber 1.3**
- **Profil** (Auto / M2 / M5 / manuell, Standard Auto): erkennt den Zeitrahmen selbst
  - **M2-Profil** (M1–M3): Mindest-RR 2,5, FVG ab 0,4 × ATR, Sweep gibt keinen ★
  - **M5-Profil**: Mindest-RR 1,5, FVG ab 0,3 × ATR – genau wie 1.3
  - manuell: Mindest-RR und FVG-Größe aus „Setup“
- **★-Fenster nach Zeit statt nach Kerzen:** Sweep ≈ 100 Min., Premium/Discount ≈ 250 Min. (M5 = 20/50 Kerzen wie bisher, M2 = 50/125 Kerzen). Der SL bleibt beim Tief/Hoch der letzten 20 Kerzen.
- Tabelle zeigt das aktive Profil, z. B. „Ibo IFVG 1.4 (M2-Profil)“
- 20 Einstellungen

**Test XAUUSD M2 (40 Tage, Trend-Filter H1, nur Signale mit Trend, beide Einstiege)**

| | Alarme | R mit Trend | R pro Alarm |
|---|---|---|---|
| 1.3 (M5-Werte) | 275 | +68,0 | 0,25 |
| **1.4 M2-Profil** | **169** | **+117,1** | **0,69** |
| 1.4 M2-Profil, Alarme ab Note B | 71 | +67,5 | 0,95 |
| zum Vergleich: SL-Fenster auch nach Zeit | 157 | +63,5 | 0,40 → verworfen |

Noten auf M2 (R pro Signal): Kerzen-Fenster mit Sweep-★ A 0,54 / B 0,38 / C 1,62 (verkehrt) → 1.4 B 0,95 / C 0,57.
Sweep auf M2: Setups ohne Sweep 1,11 R, mit Sweep 0,45 R pro Signal → auf M2 kein ★ für den Sweep. Auf M5 hilft der Sweep (+159,9 R mit / +44,8 R ohne) und bleibt ein ★.
M5 unverändert: 296 Alarme, +177,0 R mit Trend (identisch mit 1.3).
Empfehlung M2: „Alarme ab Note B“ für weniger, bessere Alarme. Hinweis: 40 Tage und auf denselben Daten gesucht – Werte eher optimistisch.

## Ibo IFVG-CISD 1.3

Datei: `indikatoren/ibo-ifvg-cisd-1.3.pine` · Zeitrahmen: M2 und M5 · in TradingView unter „Meine Skripte“

**Neu gegenüber 1.2**
- **Trend-Filter** (Aus / M5 / M15 / H1 / H4, Standard **H1**): Trend aufwärts = nur LONG-Signale, abwärts = nur SHORT-Signale, neutral = keine Signale mit Trend
- **Gegen-Trend-Signale:** „grau markieren“ (Standard: graues Label mit ⚠, graues Dreieck, **kein Alarm**) oder „ausblenden“
- Tabelle zeigt den gewählten Filter, z. B. „Trend (H1) … → nur Long“
- Zähler im Datenfenster: Ergebnis mit Trend / gegen Trend (R)
- 19 Einstellungen

**Test XAUUSD M5 (103 Tage, beide Einstiege zusammen)**

| Trend-Filter | Signale mit Trend (Alarm) | R mit Trend | R gegen Trend |
|---|---|---|---|
| M15 | 258 | −9,8 | +214,5 |
| H1 | 296 | +177,0 | +27,7 |
| H4 | 305 | +178,5 | +26,1 |

→ H1 und H4 filtern gut, M15 ist auf M5 kontraproduktiv. Standard H1 (gleich stark wie H4, reagiert schneller).

**Test XAUUSD M2 (40 Tage, beide Einstiege zusammen)**

| Trend-Filter | Signale mit Trend (Alarm) | R mit Trend | R gegen Trend |
|---|---|---|---|
| Aus | 586 | −68,7 | – |
| M5 | 242 | +19,0 | −87,7 |
| M15 | 255 | +61,6 | −130,3 |
| H1 | 275 | +68,0 | −136,7 |
| H4 | 274 | −8,9 | −59,9 |

→ Auf M2 ist der Trend-Filter Pflicht; H1 am besten, H4 zu träge. Mit H1 ≈ +1,7 R pro Tag wie auf M5, aber ≈ 7 statt 3 Signale pro Tag (≈ 0,25 R statt 0,6 R pro Signal).
Auffällig auf M2 (ohne Filter): Note A −46,8 R / Note C +49,0 R, mit Sweep −101,6 R / ohne Sweep +32,9 R – die ★ helfen auf M2 nicht. Eigene M2-Einstellungen werden geprüft.

## Ibo IFVG-CISD 1.2

Datei: `indikatoren/ibo-ifvg-cisd-1.2.pine` · Zeitrahmen: M5 · in TradingView unter „Meine Skripte“

**Neu gegenüber 1.1**
- Keine gefüllten Boxen mehr: **dünner, gepunkteter lila Rahmen genau um die invertierte FVG** (von ihrer Entstehung bis zur Inversion) mit Text „iFVG“ – passt zu FVG-Indikatoren wie Nephew Sam; zuschaltbar
- **Label an der Signal-Kerze:** blau = Plan läuft, grün = Gewinn, rot = Verlust, grau = kein Trade ausgelöst (Summe aus beiden Einstiegen in R)
- Trend in der Tabelle in der Reihenfolge **M5, M15, H1, H4**
- 17 Einstellungen

## Ibo IFVG-CISD 1.1

Datei: `indikatoren/ibo-ifvg-cisd-1.1.pine` · Zeitrahmen: M5 · in TradingView unter „Meine Skripte“

**Neu gegenüber 1.0**
- Killzones inkl. **NY PM** (13:30–16:00 NY); Hintergrund zuschaltbar (Standard aus, z. B. bei LuxAlgo ICT Killzones)
- Linien nur für den **aktuellen Plan**, mit Preisschildern rechts (Limit, SL, TP); abgeschlossene Signale nur noch als farbige Box + Ergebnis-Label
- **Tabelle oben rechts:** Status, Ablauf, Trend H4/H1/M15/M5, aktueller Plan; Größe wählbar (tiny/small/normal/large)
- **Limit-Order-Plan:** Alarm „Plan: Limit setzen“ → „nahe Limit“ → „Limit gefüllt“ / „Limit ungültig → löschen“
- Aggressiver Einstieg zuschaltbar (Standard an, Dreieck + Label)
- 16 Einstellungen

Alarm-Beispiel: `XAUUSD M5 LONG B ★★★ · Plan: Limit 3565.15 · SL 3557.29 · TP 3579.80 · RR 1.8 · aggressiv 3566.54 (RR 1.6)`

## Für später

1. Stufe 2 (ICT): **SMT-Divergenz** (NAS100/US500/US30, Gold/Silber)
2. Stufe 2 (ICT): **HTF-Bias / Draw on Liquidity** (HTF-Indikator)
3. Stufe 2 (ICT): **Liquiditäts-Levels** als Sweep-Ziele (Asia-Range, Vortag, Midnight Open)
4. **Lot-Rechner** im IFVG-CISD
5. IFVG-CISD auf **M1** abstimmen (aktuell negativ)
6. IFVG-CISD in den **LTF-Indikator** einbauen, wenn bewährt
7. **News-Filter**
8. ~~Strategie-Version~~ → erledigt in 1.5
9. **ICT-Killzones farbig im Hintergrund:** Asia rot, London blau, New York AM orange, New York PM blau
10. ~~Drawdown-Zähler~~ → erledigt in 1.5: im IFVG-CISD: größter Rückgang zwischendurch (in R) und längste Verlustserie (Anzahl Trades) im Datenfenster
11. ~~Spread/Kommission~~ → erledigt in 1.5: in der Auswertung berücksichtigen (z. B. Abzug in R pro Trade), damit die Ergebnisse realistischer sind

## Ibo IFVG-CISD 1.0

Datei: `indikatoren/ibo-ifvg-cisd-1.0.pine` · Zeitrahmen: M5 (M1 noch nicht abgestimmt) · in TradingView unter „Meine Skripte“

ICT-Modell **Inversion Fair Value Gap + Change in State of Delivery**. Long (Short spiegelverkehrt):
1. Bärische FVG (ab 0,3 × ATR) wird gemerkt.
2. **Signal:** Innerhalb von 10 Kerzen schließt eine Kerze über der FVG und über der Eröffnung ihrer mittleren Kerze (Inversion + CISD) → **aggressiver Einstieg** auf Kerzenschluss.
3. **Konservativer Einstieg:** Limit an der IFVG-Kante beim Rücklauf.
4. SL unter dem Tief der Bewegung (20 Kerzen), TP am nächsten Swing-Hoch (Swing 20, mind. RR 1,5 für den konservativen Einstieg) – gleich für beide Einstiege.
5. **Bestätigungen (★):** Sweep, Killzone (London 08–11 Wien, NY AM 08:30–11 NY, Silver Bullet 10–11 NY, blau hinterlegt), Discount/Premium, Displacement (Körper ≥ 1 × ATR), BPR. Note A = 4–5 ★, B = 2–3 ★, C = 0–1 ★.
6. Historie: die letzten 50 Signale mit Ergebnis (A = aggressiv, K = konservativ: ✓ TP, ✗ SL, – ungültig).

**Test XAUUSD (Standardwerte)**

| | M5 (103 Tage) | M1 (19 Tage) |
|---|---|---|
| Signale | 660 (davon 506 mit Sweep) | 647 |
| Aggressiv TP / SL | 236 / 403 → **+94,7 R** | 187 / 421 → −70,3 R |
| Konservativ gefüllt, TP / SL | 575, 160 / 400 → **+110,0 R** | 581, 129 / 421 → −60,1 R |
| Ergebnis mit / ohne Sweep | +159,9 R / +44,8 R | −170,6 R / +40,2 R |
| Ergebnis Note A / B / C | +27,4 / +165,0 / +12,3 R | −19,6 / −126,4 / +15,6 R |

Das Beispiel vom 27.11. (02:00 Wien, LONG) wird erkannt. Auf M1 passen die Werte noch nicht.

## Ibo LTF Entry System 1.2 (aktuell)

Datei: `indikatoren/ibo-ltf-entry-system-1.2.pine` · Zeitrahmen: M1, M2, M5 · in TradingView unter „Meine Skripte“

**Neu gegenüber 1.1**
- Kurze Labels, nur bei offenen Plänen: `LONG A 3.1 ★` (★ = starkes Level) oder `⚠ SHORT C 2.0` (gegen den Trend)
- Kurze Alarme mit Symbol und Zeitrahmen, geeignet für einen Alarm auf der ganzen Watchlist
- Plan ungültig, wenn eine Kerze durch die FVG schließt
- Schlüssel-Levels: Vortag, Vorwoche, Asia-Range (00:00–07:00 Wien), immer stark
- Session-Filter für Alarme: London (08:00–13:00 Wien), New York AM (08:30–12:00 NY), New York PM (12:00–16:00 NY)
- Zähler im Datenfenster: Pläne, mit Alarm, berührt, TP, SL, Ergebnis in R, Tage
- 26 statt rund 60 Einstellungen, kein Spread mehr
- Optimiert auf XAUUSD M5: Trend-Filter H4, Mindest-FVG-Größe 0,3 × ATR

**Alarm für die Watchlist:** Indikator auf einen M5-Chart legen → Alarm erstellen → Bedingung „Ibo LTF 1.2“ → „Any alert() function call“ → als Ziel die Watchlist „Ibo Pepperstone“ wählen.

```
XAUUSD M5 LONG B · E 2650.10 · SL 2647.80 · TP 2661.40 · RR 4.9
XAUUSD M5 LONG nahe 2650.10
XAUUSD M5 LONG berührt 2650.10
XAUUSD M5 LONG ungültig → Limit löschen
```

**Test XAUUSD M5, 103 Tage, nur Setups mit Trend**

| Einstellung | Pläne | berührt | TP / SL | Ergebnis |
|---|---|---|---|---|
| Start (Trend H1, FVG 0,2) | 170 | 102 | 14 / 87 | +18,8 R |
| Mindest-RR 2,5 | 170 | 103 | 14 / 88 | +19,2 R |
| Trend H4 | 183 | 118 | 17 / 100 | +30,7 R |
| Trend H4, nur Grab | 180 | 117 | 17 / 99 | +31,7 R |
| Trend H4, ohne Schlüssel-Levels | 178 | 115 | 16 / 98 | +23,3 R |
| **Trend H4, FVG 0,3 (Standard)** | **149** | **99** | **17 / 81** | **+42,7 R** |
| Trend H4, FVG 0,4 | 126 | 81 | 12 / 68 | +14,6 R |

Nur ein Markt und ein Zeitraum – die Werte lassen sich nicht 1:1 auf andere Märkte übertragen.

## Ibo LTF Entry System 1.1

Datei: `indikatoren/ibo-ltf-entry-system-1.1.pine` (Version 1.0 liegt weiter daneben) · Zeitrahmen: M1, M2, M5

**Ablauf**
1. **Liquidität:** Signifikante Swing-Hochs (BSL) und Swing-Tiefs (SSL). Jedes Level wird nur einmal gesweept.
2. **Sweep:** *Grab* heißt, die Kerze nimmt das Level und schließt wieder dahinter. *Sweep* heißt, der Preis bleibt mindestens X Minuten jenseits des Levels und höchstens Y Minuten.
3. **Plan:** Die erste FVG in Gegenrichtung nach dem Sweep wird zum Plan mit Entry, SL und TP. Pro Sweep gibt es einen Plan.
4. **Entry:** Obere Kante, Mitte oder untere Kante der FVG. Der SL liegt hinter der FVG, mit Puffer und Spread. Der TP liegt am nächsten signifikanten Swing, mit Mindest-RR.
5. **Ende:** Der Plan endet mit der Berührung des Limits oder wird ungültig (TP vor der Berührung erreicht oder Zeit abgelaufen). Danach wird das Ergebnis (TP/SL) als Historie gezeigt.

**Filter & Extras**
- Trendfilter per Strukturbruch: Aus, M5, M15, H1 (Standard) oder H4
- Profile: Auto (M1/M2/M5) oder Manuell
- Noten A/B/C, Alarme als Klartext oder JSON (Setup, Update, Nähe, Touch, Ungültig)
- Status-Tabelle oben rechts, optional mit Lot-Rechner und Statistik

Alle Signale kommen nur auf Kerzenschluss. Die Zeiten gelten für Europe/Vienna.

## Versionen

| Version | Änderung |
|---|---|
| 1.0 | Erste Version auf GitHub |
| 1.1 | **Trend-Filter:** Gegen-Trend-Setups werden nur markiert (⚠ GEGEN-TREND, graues Label) statt gesperrt; Alarme nur für Mit-Trend-Setups; Trend-Pivot-Stärke 5, getrennt von den Setup-Swings. **Tabelle:** Standardgröße „small“, neue Einstellung „Tabellengröße“. **Sweep:** Close-Back innerhalb von 1–3 Kerzen (Grab), Tiefe 0,1–1 × ATR, Levels nach Stärke gewichtet (+1 Note bei starkem Level, optional nur starke Levels), Reaktion per Verdrängungskerze ≥ 0,7 × ATR, abgeholte Levels sind verbraucht. Alle Werte einstellbar. |
| 1.2 | Kurze Labels (nur offene Pläne) und kurze Alarme für Watchlists, Plan ungültig bei Bruch der FVG, Schlüssel-Levels (Vortag, Vorwoche, Asia), Session-Filter für Alarme (London, NY AM, NY PM), Zähler inkl. Ergebnis in R, 26 Einstellungen, kein Spread, Standard: Trend H4 und FVG 0,3 × ATR (auf XAUUSD M5 optimiert). |
| IFVG-CISD 1.0 | Neuer Indikator nach dem ICT-Modell IFVG + CISD: aggressiver und konservativer Einstieg, Sweep/Killzone/Discount/Displacement/BPR als ★-Bestätigungen, Historie mit Ergebnis. |
| IFVG-CISD 1.1 | Killzones inkl. NY PM (Hintergrund zuschaltbar), Linien nur für den aktuellen Plan mit Preisschildern, Tabelle mit Ablauf/Trend/Plan, Limit-Order-Plan mit Nähe-Alarm, aggressiver Einstieg zuschaltbar. |
| IFVG-CISD 1.2 | IFVG als dünner lila Rahmen an der ursprünglichen FVG statt gefüllter Box, Ergebnis-Label (blau/grün/rot/grau nach R), Trend-Reihenfolge M5→H4. |
| IFVG-CISD 1.3 | Trend-Filter M5/M15/H1/H4 (Standard H1): Gegen-Trend-Signale grau ohne Alarm oder ausgeblendet; Zähler R mit/gegen Trend. |
| IFVG-CISD 1.4 | Profil Auto/M2/M5/manuell (M2: RR 2,5, FVG 0,4 × ATR, Sweep ohne ★), ★-Fenster nach Zeit statt Kerzen; M5 unverändert. |
| IFVG-CISD 1.5 | Statistik (netto, Drawdown, Serien, Geld, Aufschlüsselung, Monate, Hälften), Kapitalkurve, Strategie-Version für den Strategietester. |
| IFVG-CISD 1.4.1 | Basis 1.4: HTF-Filter (Daily-Richtung Premium/Discount + Zonen D/H4/H1), ★ bei H4+H1, BOS-Einstieg (aggressiv + FVG-Limit), Trend-Filter Standard aus. |

## In TradingView verwenden

Den Inhalt der `.pine`-Datei kopieren, im Pine-Editor einfügen und auf **Zum Chart hinzufügen** klicken.
