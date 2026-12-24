# Ibo IFVG-CISD – Versionen und Tests

[← zurück zur Übersicht](README.md)

## Übersicht

| Version | Änderung |
|---|---|
| 1.0 | Neuer Indikator nach dem ICT-Modell IFVG + CISD: aggressiver und konservativer Einstieg, Sweep/Killzone/Discount/Displacement/BPR als ★-Bestätigungen, Historie mit Ergebnis. |
| 1.1 | Killzones inkl. NY PM (Hintergrund zuschaltbar), Linien nur für den aktuellen Plan mit Preisschildern, Tabelle mit Ablauf/Trend/Plan, Limit-Order-Plan mit Nähe-Alarm, aggressiver Einstieg zuschaltbar. |
| 1.2 | IFVG als dünner lila Rahmen an der ursprünglichen FVG statt gefüllter Box, Ergebnis-Label (blau/grün/rot/grau nach R), Trend-Reihenfolge M5→H4. |
| 1.3 | Trend-Filter M5/M15/H1/H4 (Standard H1): Gegen-Trend-Signale grau ohne Alarm oder ausgeblendet; Zähler R mit/gegen Trend. |
| 1.4 | Profil Auto/M2/M5/manuell (M2: RR 2,5, FVG 0,4 × ATR, Sweep ohne ★), ★-Fenster nach Zeit statt Kerzen; M5 unverändert. |
| 1.4.2 | Limit 2 Std., eigener Alarm „aggressiv jetzt“, Lot-Rechner, Rahmen durchgehend 1–3, Killzones farbig. |
| 1.4.3 | HTF-Zone (D/H4/H1: Swing-Hoch/-Tief, offene FVG) im Label, Plan-Alarm und Tabelle; Zonen-Filter „Trend + Zone“ zuschaltbar (Standard aus). |
| 1.5 | Statistik (netto, Drawdown, Serien, Geld, Aufschlüsselung, Monate, Hälften), Kapitalkurve, Strategie-Version für den Strategietester. |
| 1.6 | Trendstreifen, H2 im Trend-Filter, Statistik und Long/Short in der Tabelle (Aufteilung zuschaltbar), Tabelle schaltbar, kurzes Label (★-Gründe im Tooltip, zuschaltbar im Label), SSL-/BSL-Linie am Sweep, CISD-Linie. |
| 1.6.1 | M15-FVG-Regel fest (M5 + M2), Stufen A+/A/B statt Sterne/Noten (M5: KZ/FVG/Disp, M2: D/P/Disp/FVG), FVG-Bestätigung statt BPR, CISD-Toleranz 0,2 × ATR auf M5, CISD-Schrift wächst mit der Linie (1–3), M15-FVG-Zone zuschaltbar. |
| 1.7 | Handelszeiten (2 Fenster, dt. Zeit, zuschaltbar), TP wählbar (Swing/RR 2,0/2,5/3,0), M2 nur frische M15-FVG, Stufe B auf M2 ausgeblendet, ein Plan-Alarm statt vieler Alarme, Rahmen und CISD-Linie verlängerbar, Statistik-Zeilen schaltbar, 27 statt 35 Einstellungen, RE10026 vorgebeugt. |
| 1.7.1 | Schalter „Einstiegs-FVG ohne Ablehnung“ (Standard aus, M5 + M2), Art der 3. Kerze der Einstiegs-FVG im Label (Kons/Exp/Abl). |
| 1.7.2 | USDX-Bestätigung H4 (Standard an), M5 mit USDX-Bestätigung Alarm ab B (Standard an), Hinweis „USDX ✓“ bei großer USDX-Kerze gegen Gold (nur Anzeige), USDX-H4-Trend in der Tabelle. |
| 1.7.3 | Schalter „Graue Signale: anzeigen / ausblenden“ für alle Grau-Gründe (ersetzt „Gegen-Trend-Signale“), graue Signale bleiben nach dem Abschluss grau. Nur Anzeige. |

## Versionsvergleich: alle Versionen auf denselben Daten (21.12.2026)

Gold (PEPPERSTONE:XAUUSD), jede Version mit ihren Standard-Einstellungen, nur Signale mit Alarm, netto wie Pepperstone Razor (0,25 $ Spread all-in + 0,125 $ Slippage auf Markt-Einstieg und SL). R = aggressiver Einstieg + Limit zusammen. Signale = Trades mit aggressivem Einstieg. Hälften nach Zeit geteilt. Testkopie in TradingView „Test 1.1-1.7.2 Versionsvergleich“ (Version über die erste Einstellung). Kontrolle: 1.7.2 trifft den Grau-Test vom 21.12. genau.

Gleiche Zeile = auf diesem Zeitrahmen genau dieselben Signale (Unterschied nur Anzeige oder Statistik).

**M5, 106 Tage (Anfang September bis 21.12.2026)**

| Version | Signale | R gesamt | R/Signal | 1. / 2. Hälfte | Drawdown | Long / Short | seit 01.12. |
|---|---|---|---|---|---|---|---|
| 1.1 = 1.2 | 670 | +264 | 0,39 | +81 / +183 | 55 | −58 / +321 | +50 |
| 1.3 = 1.4 = 1.5 | 315 | +126 | 0,40 | +42 / +84 | 79 | −45 / +171 | −37 |
| 1.4.2 = 1.4.3 = 1.6 | 315 | +130 | 0,41 | +47 / +82 | 77 | −46 / +175 | −35 |
| 1.6.1 = 1.7 = 1.7.1 | 111 | +118 | 1,06 | +54 / +65 | 24 | +22 / +97 | −11 |
| **1.7.2** | **101** | **+158** | **1,56** | **+66 / +92** | **28** | **+21 / +137** | **−1** |

**M2, 43 Tage**

| Version | Signale | R gesamt | 1. / 2. Hälfte | Drawdown |
|---|---|---|---|---|
| 1.1 = 1.2 | 661 | −60 | −55 / −5 | 140 |
| 1.3 | 313 | −14 | +36 / −50 | 102 |
| 1.4 = 1.4.2 = 1.5 = 1.6 | 218 | +10 | +73 / −62 | 98 |
| 1.6.1 | 61 | +37 | +27 / +10 | 17 |
| 1.7 = 1.7.1 | 24 | +26 | +22 / +4 | 11 |
| 1.7.2 | 13 | +22 | +21 / +2 | 7,5 |

- Größter Sprung mit 1.6.1 (M15-FVG-Regel): zwei Drittel weniger Signale, gleich viel R, ein Drittel des Drawdowns. 1.7.2 (USDX) legt auf M5 noch einmal zu.
- M2 vor 1.6.1 verlustreich oder instabil. 1.7.2 auf M2 mit 13 Signalen zu wenig für ein Urteil.
- Seit 01.12. (rund 3 Wochen) sind alle Versionen mit Trend-Filter schwach. Gewinne kommen bei allen aus Shorts (Gold fiel im Testzeitraum).
- Kleine Unterschiede bei 1.4.2 / 1.6 auf M2 (Limit 199 statt 200 Trades) sind in der Tabelle gerundet zusammengefasst.

# Details und Tests je Version

## Ibo IFVG-CISD 1.7.3 (aktuell – in Test)

Datei: `ibo-ifvg-cisd-1.7.3.pine` · Basis 1.7.2 · Zeitrahmen M2 und M5 · gebaut 24.12.2026 · Issue #38 Punkte 10 und 11 · 30 Einstellungen · TradingView „Ibo IFVG-CISD 1.7.3“

**Neu gegenüber 1.7.2 (nur Anzeige, keine Signalregel geändert)**
- **Schalter „Graue Signale“** (Gruppe Trend-Filter, ersetzt „Gegen-Trend-Signale“, #38 Punkt 10): „anzeigen“ (Standard) oder „ausblenden“. Gilt für alle grauen Signale: gegen den Trend, nicht in (frischer) M15-FVG, gegen USDX, außerhalb der Handelszeit, Ablehnungs-Kerze. Ausgeblendet: kein Label, kein Dreieck, kein IFVG-Rahmen, keine SL/TP/Limit-Linien, keine CISD-Linie, keine M15-Zone, keine Preisschilder und kein Plan in der Tabelle. Die Signale werden intern weiter berechnet und gezählt, deshalb bleiben blaue Signale, Alarme und Statistik gleich.
- **Graue Signale bleiben nach dem Abschluss grau** (#38 Punkt 11). Das Ergebnis steht weiter als ✓/✗ im Label-Text. Grün/Rot nach dem Ergebnis nur für blaue Signale.
- Unterschied zu 1.7.2 „ausblenden“: Dort wurden Gegen-Trend-Signale gar nicht erzeugt, ein verstecktes Long konnte also auf derselben Kerze ein Short durchlassen. In 1.7.3 werden graue Signale immer erzeugt und nur nicht gezeichnet, so gilt für beide Stellungen die Signalliste von 1.7.2 mit „grau markieren“ (Standard).
- Mit den Standard-Einstellungen hat jedes blaue Signal einen Alarm. Nur wer „Alarme ab Stufe“ höher stellt oder die USDX-Bestätigung ausschaltet, kann blaue Signale ohne Alarm bekommen (wie in 1.7.2).
- Für den Bot (cTrader, baut 1.7.2 nach) ändert sich nichts.

**Kontrolllauf 1.7.3 (24.12.2026, Gold M5, vor Kosten, Datenfenster, gleicher Zeitraum ≈ 102 Tage):** 1.7.2 und 1.7.3 (beide Stellungen) gleich: 755 Signale, 106 Alarm-Signale, Tabelle aggressiv +74,8 R, Limit +87,2 R.

## Ibo IFVG-CISD 1.7.2

Datei: `ibo-ifvg-cisd-1.7.2.pine` · Basis 1.7.1 · Zeitrahmen M2 und M5 · gebaut 17.12.2026 · Issue #38 Punkte 5–7 · 30 Einstellungen · TradingView „Ibo IFVG-CISD 1.7.2“

**Neu gegenüber 1.7.1**
- **USDX-Bestätigung (H4)** (Gruppe Trend-Filter, Standard an, M5 und M2, #38 Punkt 5): Ein Gold-Signal zählt nur, wenn der H4-Trend von PEPPERSTONE:USDX (gleiche Trend-Logik wie der Trend-Filter, abgeschlossene H4-Kerze) in die Gegenrichtung zeigt. Gold Long → USDX abwärts, Gold Short → USDX aufwärts. Sonst grau ohne Alarm, Hinweis „gegen USDX“ im Tooltip und in der Tabelle.
- **M5: mit USDX-Bestätigung Alarm schon ab B** (Gruppe Alarme, Standard an, #38 Punkt 6): wirkt nur im M5-Profil, nur mit USDX-Bestätigung und nur, wenn „Alarme ab Stufe“ auf A steht. M2 unverändert (Stufe B dort ausgeblendet).
- **Hinweis „USDX ✓“** (#38 Punkt 7, nur Anzeige): im Label, Tooltip, Plan-Alarm und in der Tabelle, wenn der USDX in den letzten 3 Kerzen des Chart-Zeitrahmens eine Kerze gegen das Gold-Signal mit Körper ≥ 1 × USDX-ATR hatte. Kein Filter, keine eigene Stufe. Neu prüfen mit der Endauswertung ab 09.01.2027.
- **Tabelle:** Trend-Zeile zeigt zusätzlich „USDX-H4 ▲/▼ → Gold nur Short / nur Long“.
- Mit beiden Schaltern aus gibt 1.7.2 genau die Signale von 1.7.1.

**Test (17.12.2026, Gold M5 ≈ 102 Tage, netto Razor 0,25 $ + Slippage 0,125 $, beide Einstiege, Testkopien „Test 1.7.1 USDX-Filter“ und „Test 1.7.1 USDX-Ideen“), Hälften in Klammern**

| Variante | Alarm-Signale | R netto | Drawdown |
|---|---|---|---|
| 1.7.1 (ohne USDX) | 109 | +108 (+55/+53) | 24 |
| USDX-H4, Alarme ab A | 73 | +104 (+42/+62) | 17 |
| **USDX-H4, M5 ab B (Standard 1.7.2)** | **94** | **+136 (+66/+70)** | 28 |
| ohne USDX, ab B (zum Vergleich) | 148 | +118 (+68/+51) | 40 |

- M2 (≈ 46 Tage): USDX-H4 16 Signale +40 R (+29/+11) statt 28 Signale +44 R.
- „USDX ✓“: 15 Signale +39 R (+17/+23), DD 5 – zu wenige für einen Filter.
- Gegenproben: mit TVC:DXY statt USDX 69 Signale +109 R (+42/+67), DD 14; auf OANDA-Gold 86 statt 133 Signale, +83 statt +72 R, DD 21 statt 40.
- Verworfen: Ausstieg, wenn der USDX dreht (alle Varianten schlechter), USDX direkt traden (M5 −29 R netto), mehr Risiko auf A+ (Hälften drehen), USDX-Inversion und USDX in eigener H1-/H4-FVG als Zusatz.

**Kontrolllauf 1.7.2 (17.12.2026, Gold M5, vor Kosten, Datenfenster):** Standard 94 Alarm-Signale (aggressiv +65,8 R, Limit +76,8 R) · ohne „ab B“ 73 Signale (+50,4 / +58,6 R) · USDX-Bestätigung aus 109 Signale (+51,4 / +64,4 R, = 1.7.1). Signalzahlen genau wie im Test.

## Ibo IFVG-CISD 1.7.1

Datei: `ibo-ifvg-cisd-1.7.1.pine` · Basis 1.7 · Zeitrahmen M2 und M5 · gebaut 17.12.2026 · Issue #38 Punkt 3 · 28 Einstellungen

**Neu gegenüber 1.7**
- **Schalter „Einstiegs-FVG ohne Ablehnung“** (Gruppe „Setup“, Standard aus, M5 und M2). Einstiegs-FVG = die FVG, die invertiert wird. Ihre 3. Kerze wird nach dem Schlusskurs eingeteilt (Long-Fall, also bärische FVG; Short gespiegelt):
  - **Konsolidierung:** Schluss im Docht der 2. Kerze (unter dem Körper-Tief, nicht unter dem Tief).
  - **Expansion:** Schluss unter dem Tief der 2. Kerze.
  - **Ablehnung:** Gegenkerze (grün), die im Körper der 2. Kerze schließt.
  - Sonst „–“.
  Ist der Schalter an, werden Signale mit Ablehnungs-Kerze grau und ohne Alarm (Hinweis „Ablehnungs-Kerze“ im Tooltip und in der Tabelle).
- **Label und Tabelle** zeigen immer die Art der 3. Kerze (Kons / Exp / Abl), der Tooltip ausgeschrieben.
- Sonst unverändert: mit Schalter aus gibt 1.7.1 genau die Signale von 1.7.

**Test (17.12.2026, Gold, netto wie 1.7, beide Einstiege, Testkopie „Test 1.7 3. Kerze“)**

| | M5 (≈ 101 Tage) | M2 (≈ 45 Tage) |
|---|---|---|
| ohne Filter | 109 Signale · +108 R · DD 24 R | 28 Signale · +44 R · DD 11 R |
| nur Ablehnung | 28 Signale · +3 R | 8 Signale · −2 R |
| ohne Ablehnung | 81 Signale · +105 R (Hälften 54 / 52) · DD 20 R | 20 Signale · +45 R · DD 6,5 R |

Auf HTF 1.1 schadet derselbe Filter (dort sind Ablehnungs-Signale positiv) → nur LTF.

**Kontrolle im fertigen Indikator (17.12.2026, vor Kosten, Datenfenster)**

| | M5 aus | M5 an | M2 aus | M2 an |
|---|---|---|---|---|
| Signale mit Alarm | 109 | 81 | 28 | 20 |
| Aggressiv | +51,4 R | +49,9 R | +20,7 R | +22,8 R |
| Limit | +64,4 R | +60,8 R | +25,7 R | +24,6 R |

Schalter aus = 1.7 (gleiche Signale und R). Schalter an trifft den Test.

## Ibo IFVG-CISD 1.7

Datei: `archiv/ibo-ifvg-cisd-1.7.pine` · Basis 1.6.1 · Zeitrahmen M2 und M5 · gebaut 16.12.2026 · Sammelliste in Issue #35 (Punkte 3–14) · 27 Einstellungen

**Neu gegenüber 1.6.1**
- **Handelszeiten** (Gruppe „Handelszeiten“, Standard aus): zwei Fenster in deutscher Zeit (Standard 08–12 und 14–22 Uhr). Signale außerhalb sind grau und ohne Alarm.
- **Take Profit wählbar:** Swing (Standard, wie 1.6.1) oder fester RR 2,0 / 2,5 / 3,0 je Einstieg (aggressiv ab Schlusskurs, Limit ab IFVG-Kante). Bei festem RR stehen beide TPs im Alarm, der aggressive TP als gepunktete Linie.
- **M2: nur frische M15-FVG** – die M15-FVG darf erst in den letzten 20 Kerzen zum ersten Mal berührt worden sein, sonst grau ohne Alarm. M5 unverändert.
- **Stufe B auf M2 ausgeblendet** (kein Label, kein Alarm, keine Statistik). Hebt die FVG-Bestätigung das Signal nachträglich auf A, erscheint es.
- **Weniger Alarme:** ein Plan-Alarm je Signal (Limit-Plan, dazu „aggressiv jetzt“ im selben Text), danach höchstens „gefüllt“ oder „ungültig“. „Nahe am Limit“ Standard aus. Keine alertcondition()-Einträge mehr: im TradingView-Alarm „Any alert() function call“ wählen.
- **Limit-Empfehlung:** Limit-Einstieg ist im Test besser als aggressiv; Hinweis im Tooltip „Aggressiven Einstieg anzeigen“.
- **IFVG-Rahmen und CISD-Linie verlängerbar** (je 0–200 Kerzen, Standard +10).
- **Statistik in der Tabelle** schaltbar (Zeilen „Statistik“ und „Long / Short“, Standard an).
- **Weniger Einstellungen (35 → 27):** Profil „manuell“ gestrichen; Sweep-Pflicht, Kerzen bis Inversion (10), Entry an der Kante, Mindest-SL, Historie fest; Killzone-Alarm, Plan-Schalter, Sweep-Markierung, Gründe im Label, Killzone-Hintergrund und Long/Short-Aufteilung entfernt.
- **Fehler RE10026 vorgebeugt:** linke Kante von Rahmen, CISD-Linie und M15-Zone höchstens 4900 Kerzen zurück (nur Zeichnung).

**Tests zur Planung (16.12.2026, Gold, netto, Alarm ab A):** Break-even ab +1 R schadet (M5 +109 → +42 R) → nicht eingebaut. Kerzen bis Inversion 10/12/15/20: M5 +109/+102/+95/+92 R, M2 +51/+51/+43/+43 → bleibt 10. Frische M15-FVG auf M2: 27 Signale +44,6 R gegenüber 39 alten +6,4 R (beide Hälften positiv); auf M5 kein klarer Vorteil → nur M2.

**Kontrolle im fertigen Indikator (16.12.2026, Standard-Einstellung, vor Kosten, Datenfenster)**

| | M5 (≈ 101 Tage) | M2 (≈ 45 Tage) |
|---|---|---|
| Signale gesamt / mit Alarm | 732 / 109 | 415 / 28 |
| Aggressiv | +52,4 R | +21,7 R |
| Limit | +64,4 R | +25,7 R |
| Long / Short | +24,7 / +92,0 R | +2,5 / +44,8 R |

M5 trifft den Test (108 Signale, netto +48 / +61 R). M2 trifft die Frisch-Regel (Test 27 Signale, netto +44,6 R). Zusätzlich geprüft: TP „RR 2,0“ auf M5 109 Signale +40 / +47 R; Handelszeiten an (08–12, 14–22) M5 63 Signale +23 / +36 R – die Fenster kosten hier R, deshalb Standard aus.

**Nach Kosten (16.12.2026, Pepperstone Razor, Testkopie „Test 1.7 netto“)** – Annahme 0,25 $ je Unze all-in (Rohspread ≈ 0,18 $ + Kommission 3,50 $ je Lot und Seite = 0,07 $), dazu 0,125 $ Slippage auf Markt-Einstieg und SL. Hälften nach Zeit geteilt.

| | M5 1.7 (= 1.6.1) | M2 1.6.1 | M2 1.7 |
|---|---|---|---|
| Signale mit Alarm | 109 | 66 | 28 |
| Aggressiv (1. / 2. Hälfte) | +48,3 R (23,2 / 25,1) | +19,4 R (8,8 / 10,6) | +20,3 R (8,2 / 12,0) |
| Limit (1. / 2. Hälfte) | +61,0 R (32,0 / 29,0) | +31,6 R (15,5 / 16,2) | +24,4 R (16,0 / 8,4) |
| Summe · R je Signal | +109,3 R · 1,00 | +51,0 R · 0,77 | +44,6 R · 1,59 |
| Long / Short | +21,6 / +87,8 R | +11,3 / +39,7 R | +1,7 / +43,0 R |
| max. Drawdown | 23,7 R | – | 10,9 R |

Doppelte Kosten (0,50 $ + 0,25 $ Slippage): M5 +44,2 / +57,7 R, M2 +18,8 / +23,1 R. Auf M5 sind 1.7 und 1.6.1 gleich (gleiche Signale). Auf M2 bringt 1.7 weniger als die Hälfte der Alarme bei etwa gleichem Ergebnis; das Limit verliert dabei gut 7 R, der aggressive Einstieg ist gleich.

## Ibo IFVG-CISD 1.6.1

Datei: `archiv/ibo-ifvg-cisd-1.6.1.pine` · Basis 1.6 · Zeitrahmen M2 und M5 · gebaut 13.12.2026 · Sammelliste in Issue #25 · 35 Einstellungen

**Neu gegenüber 1.6**
- **M15-FVG-Regel (fest, M5 und M2):** Ein Signal zählt nur, wenn das Extrem der Bewegung (Tief/Hoch der letzten 20 Kerzen) eine **offene M15-FVG in Signalrichtung** erreicht hat (Long: bullische M15-FVG, Short: bärische). Die Zone muss vor dem Extrem entstanden sein; überrannte Zonen (Docht durch die Zone) zählen, ungültig erst bei Schluss jenseits der fernen Kante. Signale ohne M15-FVG sind grau (⚠) und ohne Alarm – wie Gegen-Trend-Signale.
- **M15-FVG-Zone anzeigen** (Standard aus): hellblaue Box der auslösenden Zone. Standard aus, weil Ibo den Nephew-FVG-Indikator nutzt.
- **Setup-Stufen statt Sterne/Noten:** A+ = 2–3 Bestätigungen, A = 1, B = 0. Bestätigungen **M5:** Killzone, FVG, Displacement · **M2:** Disc/Prem, Displacement, FVG. Sweep und BPR sind keine Bestätigung mehr (Sweep-Linie bleibt). Label z. B. „SHORT A+ 1.8“, Gründe im Tooltip. „Alarme ab Stufe“ B/A/A+, **Standard A**.
- **FVG-Bestätigung** (ersetzt BPR): neue FVG in Signalrichtung auf der Signal-Kerze oder den 2 Kerzen danach (mit oder ohne Überlappung). Kommt sie nachträglich und hebt das Signal über die Alarm-Stufe, kommt der Plan-Alarm „(nachträglich)“, solange das Limit noch wartet.
- **CISD-Toleranz 0,2 × ATR** fest im M5-Profil (Schluss über Oberkante und über CISD-Level − 0,2 × ATR); M2 ohne Toleranz.
- **CISD-Linie Stärke 1–3** steuert auch die Schrift: 1 = winzig, 2 = klein, 3 = normal.
- RSI-Stern und News-Filter bewusst nicht eingebaut (RSI ohne Nutzen in M15-FVG; News prüft Ibo im Wirtschaftskalender).

**Tests zur Planung (Gold, Trend H1, netto, beide Einstiege; Testskripte „Test 1.6 …“ in TradingView)**

| | Signale mit Alarm | R / Signal | Summe |
|---|---|---|---|
| M5 1.6 (103 Tage) | 308 | +0,44 | +134 R |
| M5 1.6.1, Alarm ab A | 112 | +1,19 | +133 R |
| M2 1.6 (40 Tage) | 203 | +0,51 | +104 R |
| M2 1.6.1, Alarm ab A | 60 | +1,22 | +73 R |

- M15-FVG auf M5: in M15-FVG 142 Signale +0,90 R, ohne 166 Signale +0,04 R. Mindestgröße der M15-FVG (0,2–0,5 × ATR) und „nicht überrannt“ machen es schlechter.
- M2: in M15-FVG 80 Signale +0,69 R (Hälften 0,74/0,65), außerhalb 123 Signale +0,40 R (Hälften 0,92/0,14).
- CISD-Toleranz 0,2 in M15-FVG: M5 140 → 153 Signale, R/Signal gleich (0,91); M2 0,70 → 0,49 → nur M5.
- Stufen (in M15-FVG): M5 A+ 58 Signale +1,37 R, A 54 +0,99, B 41 +0,16 · M2 A+ 30 +1,35, A 30 +1,08, B 19 −0,94.
- Vorsicht: kurze Datenbasis, Gold fiel im Zeitraum (4465 → 3700); M5 Long +0,02 R, Short +1,59 R pro Signal. Vorwärtstest 2–4 Wochen.

**Kontrolle im fertigen Indikator (13.12.2026, Standard-Einstellung, vor Kosten, Datenfenster)**

| | M5 (≈ 103 Tage) | M2 (≈ 40 Tage) |
|---|---|---|
| Signale gesamt / mit Alarm | 753 / 113 | 450 / 61 |
| Aggressiv | +57,2 R | +29,4 R |
| Limit | +71,4 R | +40,4 R |
| Long / Short | +24,7 / +103,9 R | +20,9 / +48,9 R |

Die Zahl der Alarm-Signale trifft den Test (113 statt 112, 61 statt 60). Die R-Summe liegt etwas unter dem Testwert (M5 +129 statt +133 R, M2 +70 statt +73 R), obwohl der Test nach Kosten rechnet. Wahrscheinlich kleine Unterschiede in Zählweise und Zeitfenster zwischen Testskript und Indikator (nicht im Einzelnen geprüft).

## Ibo IFVG-CISD 1.6 (in Nutzung)

Datei: `archiv/ibo-ifvg-cisd-1.6.pine` · Basis 1.4.2 · Zeitrahmen M2 und M5 · gebaut 07.12.2026

**Neu gegenüber 1.4.2** (Signale, SL, TP und Alarme unverändert)
- **Trendstreifen** am unteren Rand: grün = Trend des Trend-Filters aufwärts, rot = abwärts, leer = neutral (Schalter „Trendstreifen anzeigen“, Standard an)
- **H2 im Trend-Filter** (Aus, M5, M15, H1, H2, H4; Standard bleibt H1) und H2-Pfeil in der Trend-Zeile der Tabelle
- **Statistik in der Tabelle** (Zeile „Statistik (… Tage, vor Kosten)“): `Aggressiv Anzahl · Trefferquote · R | Limit …` – zählt nur Alarm-Signale (folgt „Alarme ab Note“ und „Alarme nur in Killzones“), Limit nur wenn gefüllt, Kerze mit SL und TP zählt als SL
- **Long / Short** in der Tabelle: Anzahl Signale und R je Richtung; mit „Long/Short nach Einstieg aufteilen“ (Standard aus) zwei Zeilen mehr mit aggressiv und Limit je Richtung
- **Tabelle anzeigen** (ein/aus)
- **Kurzes Label:** nur Richtung, Note, ★ und RR, z. B. „LONG B ★★ 1.8“. Die ★-Gründe (Sweep, KZ, Disc/Prem, Disp, BPR) stehen im Tooltip (Maus über das Label) und in der Plan-Zeile der Tabelle; Schalter „★-Gründe im Label“ (Standard aus) zeigt sie zusätzlich im Label
- **Sweep sichtbar:** bei Signalen mit Sweep gepunktete graue Linie am abgeholten Level mit „SSL“ (Long) bzw. „BSL“ (Short), auch auf M2 (Schalter „Sweep markieren“, Standard an); „Sweep verlangen“ heißt jetzt „Nur Signale mit Sweep“
- **CISD sichtbar:** schwarze, durchgehende Linie auf der Eröffnung der mittleren FVG-Kerze, von dieser Kerze bis zur Signal-Kerze, rechts daneben „CISD“ (Schalter „CISD markieren“, Standard an; „CISD-Linie Stärke“ 1–4, Standard 1); Testfall Gold M5 27.11., 02:00 → Linie auf 3566,05
- Datenfenster: zusätzlich „Tabelle: aggressiv / Limit / Long / Short (R)“
- 34 Einstellungen

**Kontrolle (Gold, Standard-Einstellung, vor Kosten)** – die Tabellen-Statistik trifft die Werte aus dem CISD-Test:

| | M5 (≈ 106 Tage) | M2 (≈ 43 Tage) |
|---|---|---|
| Aggressiv | +99,3 R | +53,3 R |
| Limit | +87,3 R | +52,8 R |
| Long / Short | −34,5 / +221,1 R | +33,7 / +72,3 R |

Hinweis: Die CISD-Linie ist schwarz und auf einem dunklen Chart-Hintergrund kaum zu sehen.

## Ibo IFVG-CISD 1.4.3 (Alternative – nicht genutzt)

Datei: `archiv/ibo-ifvg-cisd-1.4.3.pine` · Basis 1.4.2 · 27 Einstellungen

- **HTF-Zonen:** Swing-Hoch/-Tief (letzte 3, ± 0,3 × H1-ATR) und offene FVGs (letzte 3) auf **Daily, H4 und H1**. Long: das Tief der Bewegung (SL-Bereich) erreicht ein Swing-Tief oder eine bullische FVG; Short spiegelverkehrt.
- **Zone immer angezeigt** (nur Hinweis): im Label (z. B. „H4 Tief · H1 FVG“), im Plan-Alarm und in der Tabelle (Zeile Plan).
- **Neue Einstellung „Zonen-Filter (Trend + Zone)“, Standard aus.** An: ein Signal braucht den Trend **und** eine Zone, sonst grau ohne Alarm. Empfehlung: auf M5 nach Geschmack, auf M2 aus lassen.
- Kein Zone-allein-Modus, kein Extra-★, keine Woche, keine Zonen-Zeichnung – bewusst einfach gehalten.
- Mit Zonen-Filter aus rechnet 1.4.3 exakt wie 1.4.2.

**Prüfung der fertigen Version (Gold M5, ≈ 106 Tage, beide Einstiege, brutto)**

| Einstellung | Signale mit Alarm | R passend |
|---|---|---|
| Standard (Trend H1, Zonen-Filter aus) | 301 | +178,4 |
| Zonen-Filter an (Trend H1 + Zone) | 176 | +145,6 |

**Erster Test Gold (beide Einstiege, brutto)**

| | Signale | an Zone | R an Zone | R ohne Zone |
|---|---|---|---|---|
| M5 (≈ 106 Tage) | 672 | 483 (72 %) | +195,4 | +20,1 |
| M2 (≈ 43 Tage) | 401 | 233 (58 %) | −58,9 | +29,2 |

Zum Vergleich 1.4.2 mit Trend-Filter H1: M5 301 Signale, +178,4 R · M2 175 Signale, +113,1 R.

**Varianten (Gold, passende Signale, beide Einstiege, brutto)**

| Variante | M5 Signale | M5 R | R/Signal | M2 Signale | M2 R |
|---|---|---|---|---|---|
| nur Trend H1 (= 1.4.2) | 301 | +178,4 | 0,59 | 175 | +113,1 |
| nur Zone (D/H4/H1, je 3) | 483 | +195,4 | 0,40 | 233 | −58,9 |
| nur Zone (je 1) | 420 | +108,4 | 0,26 | – | – |
| **Zone + Trend (D/H4/H1, je 3)** | **176** | **+145,6** | **0,83** | 81 | +1,7 |
| Zone + Trend (je 1) | 161 | +132,7 | 0,82 | – | – |
| Zone + Trend (nur D/H4) | 96 | +85,5 | 0,89 | – | – |

→ Auf M5 macht „Zone + Trend“ die Signale besser (0,83 statt 0,59 R pro Signal, 40 % weniger Alarme), aber das Gesamtergebnis ist kleiner. Auf M2 schadet der Zonen-Filter klar. Deshalb: Zonen-Filter als Schalter (Standard aus), Zone immer als Hinweis im Label.

## Ibo IFVG-CISD 1.4.2 (archiviert, Basis von 1.6)

Datei: `archiv/ibo-ifvg-cisd-1.4.2.pine` · Basis 1.4 · Zeitrahmen M2 und M5

**Neu gegenüber 1.4**
- **Limit gilt 2 Stunden** (vorher 100 Kerzen ≈ 8 Std. auf M5)
- **Eigener Alarm „aggressiv jetzt“** (zuschaltbar); der Plan-Alarm enthält den aggressiven Teil nicht mehr
- **Lot-Rechner** in der Tabelle: Lot für Limit und aggressiv aus Depot (3.300 €), Risiko % (0,5 %) und SL-Abstand; Kontraktgröße Auto (XAUUSD 100, XAGUSD 5000, Indizes 1, SPOTCRUDE 100) – bitte im MetaTrader prüfen
- **Rahmen durchgehend**, Stärke 1–3 (Standard 2), volle Farbe
- **Killzones farbig** (zuschaltbar): Asia rot (nur Anzeige, kein ★), London hellblau, NY AM orange, NY PM dunkelblau
- 26 Einstellungen
- Getestet und **wieder entfernt**, weil sie nichts bringen: Break-even bei +1 R, „nur ein offener Plan je Richtung“, aggressiver Einstieg nur ab RR 1

**Tests Gold, nur Signale mit Trend (beide Einstiege, brutto)**

| Änderung | M5 (≈ 106 Tage) | M2 (≈ 43 Tage) |
|---|---|---|
| Basis (wie 1.4) | +173,5 R | +111,1 R |
| Limit 2 Std. | **+178,4 R** | **+113,1 R** |
| Aggressiv nur ab RR 1 | +166,8 R ✗ (entfernt) | +111,9 R |
| Break-even bei +1 R | +65,9 R ✗ (entfernt) | – |
| Nur ein offener Plan | +54,6 R ✗ (entfernt) | – |

**Untersuchung der schwachen Longs** (Strategietester, Gold M5, Dez 2025 – Nov 2026)

| Variante | Long Profit-Faktor | Short Profit-Faktor |
|---|---|---|
| Standard (Trend H1) | 0,57 | 1,00 |
| nur Killzones | 0,63 | 0,95 |
| Sweep verlangen | 0,59 | 1,05 |
| Trend H4 | 0,64 | 0,98 |

→ Die Longs verlieren auf M5 mit **jedem** Filter, auch in der Phase, in der Gold nicht gefallen ist. Kein Filter repariert das. Auf H1 liegen die Longs bei ±0 (Profit-Faktor 1,08).

**Trade-Notiz:** `trade-journal-vorlage.csv` in Excel öffnen und jeden echten Trade eintragen. Nach ein paar Wochen vergleichen wir deine Trades mit den ungefilterten Indikator-Signalen.

## Ibo IFVG-CISD 1.4

Entscheidung: 1.4 bleibt die Basis (weiterentwickelt als 1.4.2). Der HTF-Abgleich (Daily-Richtung, Zonen auf H4/H1/D) erfolgt manuell im parallelen HTF-Chart. 1.5 (Statistik) wird erst übernommen, wenn 1.4 ausgereift ist.

**1.4 auf höheren Zeitrahmen (Strategietester, Gold, gleiche Signale, 0,5 % Risiko pro Einstieg, netto Spread)**

| Zeitrahmen | Zeitraum | Trades | Profit-Faktor | Ergebnis | Max. DD | Long / Short |
|---|---|---|---|---|---|---|
| M5 (Filter H1) | Dez 2025 – Aug 2026 | 1.318 | 0,78 | −2.797 € | 86 % | PF 0,57 / 1,03 |
| M15 (Filter H1) | Dez 2025 – Nov 2026 | 520 | 0,96 | −210 € | 24 % | PF 0,67 / 1,23 |
| H1 (Filter H4) | Dez 2025 – Nov 2026 | 128 | 1,98 | +1.039 € | 10,7 % | PF 1,08 / 2,62 |
| H1 (Filter H4) | Dez 2025 – Aug 2026 | 65 | 1,06 | +37 € | 9,1 % | PF 0,40 / 1,61 |

→ H1 verliert in der schwierigen Phase nicht (≈ ±0), gewinnt im Abwärtstrend und hat den kleinsten Drawdown – aber wenige Trades (≈ 2–3 pro Woche) und schwache Longs. M15 bringt nichts.

Datei: `archiv/ibo-ifvg-cisd-1.4.pine` · Zeitrahmen: M2 und M5 · in TradingView unter „Meine Skripte“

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

## Ibo IFVG-CISD 1.5 + Strategie (Prüfwerkzeug)

Dateien: `ibo-ifvg-cisd-1.5.pine` (Indikator) · `ibo-ifvg-cisd-1.5-strategie.pine` (Strategietester)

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

## Ibo IFVG-CISD 1.3

Datei: `archiv/ibo-ifvg-cisd-1.3.pine` · Zeitrahmen: M2 und M5 · in TradingView unter „Meine Skripte“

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

Datei: `archiv/ibo-ifvg-cisd-1.2.pine` · Zeitrahmen: M5 · in TradingView unter „Meine Skripte“

**Neu gegenüber 1.1**
- Keine gefüllten Boxen mehr: **dünner, gepunkteter lila Rahmen genau um die invertierte FVG** (von ihrer Entstehung bis zur Inversion) mit Text „iFVG“ – passt zu FVG-Indikatoren wie Nephew Sam; zuschaltbar
- **Label an der Signal-Kerze:** blau = Plan läuft, grün = Gewinn, rot = Verlust, grau = kein Trade ausgelöst (Summe aus beiden Einstiegen in R)
- Trend in der Tabelle in der Reihenfolge **M5, M15, H1, H4**
- 17 Einstellungen

## Ibo IFVG-CISD 1.1

Datei: `archiv/ibo-ifvg-cisd-1.1.pine` · Zeitrahmen: M5 · in TradingView unter „Meine Skripte“

**Neu gegenüber 1.0**
- Killzones inkl. **NY PM** (13:30–16:00 NY); Hintergrund zuschaltbar (Standard aus, z. B. bei LuxAlgo ICT Killzones)
- Linien nur für den **aktuellen Plan**, mit Preisschildern rechts (Limit, SL, TP); abgeschlossene Signale nur noch als farbige Box + Ergebnis-Label
- **Tabelle oben rechts:** Status, Ablauf, Trend H4/H1/M15/M5, aktueller Plan; Größe wählbar (tiny/small/normal/large)
- **Limit-Order-Plan:** Alarm „Plan: Limit setzen“ → „nahe Limit“ → „Limit gefüllt“ / „Limit ungültig → löschen“
- Aggressiver Einstieg zuschaltbar (Standard an, Dreieck + Label)
- 16 Einstellungen

Alarm-Beispiel: `XAUUSD M5 LONG B ★★★ · Plan: Limit 3565.15 · SL 3557.29 · TP 3579.80 · RR 1.8 · aggressiv 3566.54 (RR 1.6)`

## Ibo IFVG-CISD 1.0

Datei: `archiv/ibo-ifvg-cisd-1.0.pine` · Zeitrahmen: M5 (M1 noch nicht abgestimmt) · in TradingView unter „Meine Skripte“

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

# Tests zur Planung von 1.6 (Stand 02.12.2026)

Gold (PEPPERSTONE:XAUUSD), Standard-Einstellungen von 1.4.2 (Trend-Filter H1), **vor Kosten**. Die Zeiträume sind das, was TradingView an Historie liefert (M5 ≈ 101 Tage, M2 ≈ 45 Tage) – in beiden war Gold im **Abwärtstrend**. Das Zeitfenster verschiebt sich täglich, deshalb weichen die Werte leicht von früheren Tests ab.

## Statistik, wie sie in die Tabelle kommt (nur Signale mit Trend)

| | M5 (≈ 101 Tage) | M2 (≈ 45 Tage) |
|---|---|---|
| Signale mit Trend (Alarm) | 293 | 191 |
| Aggressiv (Kerzenschluss) | 126 TP / 160 SL → 44 % → **+105 R** | 63 TP / 125 SL → 34 % → **+62 R** |
| Limit gefüllt | 238 von 293 (81 %) | 167 von 191 (87 %) |
| Limit-Ergebnis | 82 TP / 150 SL → 35 % → **+89 R** | 42 TP / 123 SL → 26 % → **+49 R** |
| **Gesamt** | **+194 R** (0,66 R je Signal) | **+111 R** (0,58 R je Signal) |
| Note A / B / C | +43 / +112 / +39 R | −6 / +68 / +49 R |

Zum Vergleich alle Signale inklusive Gegen-Trend: M5 653 Signale, aggressiv +120 R, Limit +130 R, davon gegen den Trend +55 R · M2 436 Signale, aggressiv +12 R, Limit −16 R, davon gegen den Trend **−114 R**. Der Trend-Filter ist also vor allem auf M2 wichtig.

## Long und Short getrennt (Filter H1, Signale mit Trend)

| | Long | Short | zusammen |
|---|---|---|---|
| M5 | 105 Signale · **−38 R** | 189 Signale · **+232 R** | +194 R |
| M2 | 71 Signale · +33 R | 120 Signale · +77 R | +111 R |

Auf M5 trägt der Short-Teil das gesamte Ergebnis. Das war eine Abwärtsphase von Gold; ob die Longs in einem Aufwärtstrend besser laufen, ist **offen** (Erwartung: ja, noch nicht geprüft). Frühere Tests (Strategietester, Dez 2025 – Aug 2026) zeigten Longs auf M5 mit jedem Filter schwach (Profit-Faktor 0,57–0,64).

## H2 als Trend-Filter

| Chart | Filter | Signale mit Trend | Ergebnis | Long | Short |
|---|---|---|---|---|---|
| M5 | **H1** | 294 | **+194 R** | −38 | +232 |
| M5 | H2 | 301 | +157 R | −73 | +230 |
| M5 | H4 | 306 | +167 R | −54 | +222 |
| M2 | **H1** | 191 | **+111 R** | +33 | +77 |
| M2 | H2 | 182 | +25 R | −4 | +29 |
| M2 | H4 | 188 | −23 R | −30 | +7 |

→ H1 ist auf beiden Charts am besten, H2 liegt dazwischen, H4 auf M2 negativ. Die Shorts sind mit jedem Filter ähnlich gut, der Unterschied entsteht bei den Longs. H2 kommt als Auswahl-Option dazu, **Standard bleibt H1**. Kleine Stichprobe, nur eine Marktphase.

## CISD: unsere Definition gegen Lehrbuch (Stand 07.12.2026)

Frage zu Punkt 7 (CISD-Linie): Wo genau liegt der CISD? Verglichen wurden drei Varianten, alles andere wie 1.4.2 (Standard-Einstellungen, Trend-Filter H1, nur Signale mit Trend, beide Einstiege, **vor Kosten**):

- **Unsere (1.4.2):** Schluss über der Eröffnung der **mittleren FVG-Kerze** (Short spiegelverkehrt).
- **Lehrbuch (ICT):** Schluss über der Eröffnung der **ersten Kerze der letzten bärischen Serie** vor der Signal-Kerze (Short: bullische Serie).
- **Ohne CISD:** nur die Inversion (Schluss über der FVG-Kante).

**M5 (ab 24.08.2026, ≈ 105 Tage)**

| | Signale | Aggressiv | Limit | **Gesamt** | pro Signal | Long / Short |
|---|---|---|---|---|---|---|
| Unsere | 300 | 43 % · +99 R | 34 % · +87 R | **+187 R** | 0,62 | −35 / +221 |
| Lehrbuch | 304 | 43 % · +108 R | 35 % · +99 R | **+207 R** | 0,68 | −20 / +227 |
| Ohne CISD | 363 | 39 % · +121 R | 34 % · +119 R | **+240 R** | 0,66 | −10 / +250 |

**M2 (ab 26.10.2026, ≈ 42 Tage)**

| | Signale | Aggressiv | Limit | **Gesamt** | pro Signal | Long / Short |
|---|---|---|---|---|---|---|
| Unsere | 187 | 32 % · +54 R | 25 % · +54 R | **+108 R** | 0,58 | +34 / +74 |
| Lehrbuch | 199 | 32 % · +50 R | 25 % · +51 R | **+100 R** | 0,50 | +23 / +78 |
| Ohne CISD | 227 | 29 % · +55 R | 25 % · +57 R | **+112 R** | 0,49 | +21 / +91 |

Kontrolle: „Unsere“ trifft die früheren Tests (+194 R auf M5, +111 R auf M2), die Testkopie rechnet also wie 1.4.2.

→ **Lehrbuch gegen unsere:** kleiner Unterschied, der sich je nach Zeitrahmen dreht (M5 +20 R, M2 −8 R), also Zufallsbereich. Die Lehrbuch-Definition ist nicht automatisch strenger: Die letzte bärische Serie ist oft nur eine kleine Kerze kurz vor dem Signal, deren Eröffnung tiefer liegt. Das Beispiel 27.11., 02:00 würde sie **nicht** erkennen (Serie ab 01:35, Eröffnung 3570,57 > Schluss 3566,54).
→ **Ohne CISD:** mehr Signale und auf M5 mehr R insgesamt, aber niedrigere Trefferquote beim aggressiven Einstieg (39 % statt 43 %) und pro Signal nicht besser; auf M2 bringt der CISD kaum etwas.
→ **Entscheidung (07.12.2026, Ibo): unsere Definition bleibt.** Die CISD-Linie in 1.6 (Punkt 7) liegt auf der Eröffnung der mittleren FVG-Kerze (Testfall 27.11.: 3566,05) und läuft von dieser Kerze bis zur Signal-Kerze. Nur eine Marktphase (Gold im Abwärtstrend) – ein Hinweis, kein Beweis.

## Trend-Filter: „Auto“ oder H1 (Stand 08.12.2026)

Frage: Der iFVG-HTF hat beim Trend-Filter „Auto“ (Filter-Zeitrahmen passt sich dem Chart an), 1.6 nicht. In 1.6 ist der Filter für M2 und M5 auf H1 abgestimmt und getestet (H1 schlägt H2 und H4, siehe „H2 als Trend-Filter“), ein „Auto“ würde auf beiden Zeitrahmen ohnehin H1 wählen.
→ **Entscheidung (08.12.2026, Ibo): bei H1 bleiben, kein „Auto“.**

## Nur Shorts bei H1 und H4 abwärts (Stand 08.12.2026)

Frage: Wird man profitabler, wenn man im Abwärtstrend nur Shorts nimmt, und zwar nur, wenn H1 **und** H4 abwärts zeigen? Gold, 1.6 mit Standard-Einstellungen, vor Kosten, beide Einstiege einzeln gezählt. „Rückgang“ = größter Verlust vom letzten Hoch (R), „Serie“ = längste Folge von Verlust-Trades.

**M5 (≈ 107 Tage)**

| | Signale | Aggressiv | Limit | **Gesamt** | pro Signal | Rückgang | Serie |
|---|---|---|---|---|---|---|---|
| Alle wie 1.6 (H1) | 303 | 43 % · +98 R | 34 % · +86 R | **+185 R** | 0,61 | 35 R | 18 |
| **Nur Short, H1 + H4 ▼** | 139 | **50 %** · +77 R | **44 %** · +84 R | **+161 R** | **1,16** | **16 R** | 15 |
| H1 + H4 gleich, beide Richtungen | 179 | 43 % · +58 R | 36 % · +64 R | +122 R | 0,68 | 32 R | 30 |

**M2 (≈ 44 Tage)**

| | Signale | Aggressiv | Limit | **Gesamt** | pro Signal | Rückgang | Serie |
|---|---|---|---|---|---|---|---|
| Alle wie 1.6 (H1) | 194 | 31 % · +53 R | 25 % · +55 R | **+108 R** | 0,56 | 30 R | 30 |
| **Nur Short, H1 + H4 ▼** | 74 | 37 % · +37 R | 32 % · +44 R | **+81 R** | **1,10** | **14 R** | 14 |
| H1 + H4 gleich, beide Richtungen | 112 | 32 % · +41 R | 28 % · +50 R | +92 R | 0,82 | 22 R | 22 |

→ „Nur Short“ bringt etwas weniger R insgesamt (M5 −24 R), aber etwa doppelt so viel pro Signal und nur halb so große Rückgänge (M5 16 statt 35 R, bei 0,5 % Risiko ≈ 8 % statt 17 % des Depots).
→ Longs bleiben auf M5 schwach, auch bei H1 + H4 aufwärts (−39 R); auf M2 sind sie im Plus. „Beide Richtungen mit H1 + H4“ ist schlechter als die anderen beiden Varianten.
→ Vorsicht: „nur Short“ wurde gewählt, *weil* Shorts in dieser Phase gewonnen haben (Blick im Nachhinein). Dreht Gold nach oben, gibt es keine Signale mehr.

## Fester TP 2:1 statt Swing-TP (nur Short, H1 + H4 ▼, Stand 08.12.2026)

Fester TP = doppelter eigener SL-Abstand je Einstieg (aggressiv und Limit haben dadurch verschiedene TPs). Sonst wie oben.

**M5 (≈ 107 Tage)**

| TP | Signale | Aggressiv | Limit | **Gesamt** | pro Signal | Rückgang | Serie |
|---|---|---|---|---|---|---|---|
| Swing (wie 1.6) | 139 | 50 % · +77 R | 44 % · +84 R | **+161 R** | 1,16 | 16 R | 15 |
| **fest 2:1** | 167 | 49 % · +76 R | **50 %** · +70 R | **+146 R** | 0,87 | **15 R** | **10** |
| fest 3:1 (Vergleich) | 167 | 38 % · +88 R | 41 % · +92 R | +180 R | 1,08 | 37 R | 29 |

**M2 (≈ 44 Tage)**

| TP | Signale | Aggressiv | Limit | **Gesamt** | pro Signal | Rückgang | Serie |
|---|---|---|---|---|---|---|---|
| Swing (wie 1.6) | 74 | 37 % · +37 R | 32 % · +44 R | **+81 R** | 1,10 | 14 R | 14 |
| fest 2:1 | 92 | 40 % · +19 R | 39 % · +14 R | +33 R | 0,36 | 11 R | 10 |

→ M5: 2:1 ist ruhiger (Serie 10 statt 15, jeder zweite Trade gewinnt), bringt aber 15 R weniger. Mehr Signale (167 statt 139), weil kein Swing-Ziel nötig ist – die zusätzlichen sind schwächer.
→ M2: 2:1 deutlich schlechter (+33 statt +81 R); die Swing-Ziele liegen dort meist weiter als 2:1 (Profil verlangt RR 2,5).
→ 3:1 auf M5 bringt am meisten, aber mit doppeltem Rückgang (37 R) und 29 Verlusten in Folge – kaum durchzuhalten.
→ **Entscheidung (08.12.2026, Ibo): nicht in 1.6 eingebaut** – keine Einstellungen „TP: Swing / fest RR“ und „Nur Shorts bei H1 + H4 abwärts“. Nur eine Marktphase, vor Kosten.

# ICT-Ideen getestet (Stand 03.12.2026)

Gold (PEPPERSTONE:XAUUSD), Standard-Einstellungen von 1.4.2 (Trend-Filter H1), nur Signale mit Trend, aggressiver und Limit-Einstieg zusammen, **vor Kosten**. Ergebnis: **keine der Ideen kommt in die 1.6.** Alle Zahlen sind ein Hinweis, kein Beweis (ca. 100 Tage M5, 45 Tage M2, eine Marktphase, teils sehr kleine Stichproben).

Grundlinie dieser Tests: M5 663 Signale, Long 108 · −28,5 R, Short 190 · +223,1 R (zusammen **+194,6 R**) · M2 Long 75 · +45,5 R, Short 123 · +87,1 R (zusammen **+132,6 R**).

## B: Ziel an Liquiditäts-Levels statt am nächsten Swing

Levels: Asia-Hoch/-Tief (20:00–02:00 New York) und Vortag-Hoch/-Tief.

| Chart | TP-Regel | Long | Short | Summe |
|---|---|---|---|---|
| M5 | Swing (aktuell) | 108 · −28,5 R | 190 · +223,1 R | **+194,6 R** |
| M5 | nur Level | 66 · −15,9 R | 141 · +160,1 R | +144,1 R |
| M5 | Level, sonst Swing | 108 · −31,4 R | 190 · +164,8 R | +133,4 R |
| M2 | Swing (aktuell) | 75 · +45,5 R | 123 · +87,1 R | **+132,6 R** |
| M2 | nur Level | 51 · −26,0 R | 82 · −1,1 R | −27,1 R |
| M2 | Level, sonst Swing | 77 · +7,0 R | 123 · +49,8 R | +56,8 R |

→ Der Swing als Ziel ist auf beiden Charts klar besser. Die Levels liegen meist zu weit weg.

## A: Sweep eines großen Levels als Bestätigung (★)

Gemeint: Der Kurs nimmt kurz vor dem Signal ein Asia- oder Vortag-Level zum ersten Mal (Fenster in Minuten).

| Chart | Fenster | Signale mit Level-Sweep | Ergebnis | Signale ohne |
|---|---|---|---|---|
| M5 | 100 | 7 | −8,2 R | 291 |
| M5 | 300 | 9 | −3,9 R | 289 |
| M5 | 720 | 17 | −2,7 R | 281 |
| M2 | 100 | 1 | −2 R | 197 |

→ Solche Sweeps sind selten (selbst mit 12 Stunden nur etwa 6 % der Signale) und bringen keinen erkennbaren Vorteil. Passt zum kleinen Sweep („Sweep verlangen“), der auch kaum etwas bringt.

## D: OTE-Zone (62–79 % Rücklauf)

Tiefe des Limits an der IFVG-Kante in der Bewegung (Tief bis Hoch):

| Tiefe | M5 | M2 |
|---|---|---|
| unter 50 % | 261 Signale · +180,1 R | 178 · +120,4 R |
| 50 bis 62 % | 30 · +18,0 R | 15 · +10,0 R |
| **62 bis 79 % (OTE)** | **7 · −3,5 R** | **4 · +4,2 R** |
| über 79 % | 0 | 1 · −2 R |

Limit statt an der IFVG-Kante in der OTE-Zone:

| Chart | Limit-Lage | Long | Short | Summe |
|---|---|---|---|---|
| M5 | IFVG-Kante (aktuell) | 108 · −28,5 R | 190 · +223,1 R | **+194,6 R** |
| M5 | 62 % | 108 · −14,2 R | 204 · +193,2 R | +179,0 R |
| M5 | 70,5 % | 106 · −9,2 R | 202 · +142,3 R | +133,1 R |
| M2 | IFVG-Kante (aktuell) | 75 · +45,5 R | 123 · +87,1 R | **+132,6 R** |
| M2 | 62 % | 80 · +34,0 R | 137 · +49,5 R | +83,5 R |
| M2 | 70,5 % | 80 · +28,2 R | 142 · +62,6 R | +90,8 R |

→ Als ★ erscheint die OTE-Zone fast nie, als Einstieg ist sie schlechter (der Zielwert ändert sich mit dem Einstieg, das betrifft auch den aggressiven Teil). Die M5-Longs werden mit tieferem Limit weniger schlecht, die Shorts dafür deutlich schlechter.

## DXY (Dollar-Index, PEPPERSTONE:USDX) als Filter oder Bestätigung

„Passt“ = Long bei fallendem, Short bei steigendem Dollar (Strukturbruch-Trend des DXY).

| Chart | DXY-Trend auf | Richtung | passt: Signale · R | passt nicht: Signale · R |
|---|---|---|---|---|
| M5 | H1 | Long | 60 · −14 R | 48 · −14 R |
| M5 | H1 | Short | 125 · +117 R | 65 · +106 R |
| M5 | H4 | Long | 44 · −25 R | 64 · −3 R |
| M5 | H4 | Short | 160 · +211 R | 30 · +12 R |
| M2 | H1 | Long | 33 · +30 R | 42 · +15 R |
| M2 | H1 | Short | 87 · +39 R | 36 · +48 R |

→ Kein einheitliches Bild (je nach Zeitrahmen und Chart gegensätzlich), die Daten stammen aus einer reinen „Dollar steigt, Gold fällt“-Phase. Idee verworfen.

## Weitere verworfene Ideen

- **Breaker-Block** als Bestätigung: zu aufwendig und zu viel Auslegung, nicht getestet.
- Früher schon getestet und entfernt: Break-even bei +1 R, „nur ein offener Plan je Richtung“, Filter „nur Killzones“ und „Sweep verlangen“ (siehe 1.4.2).

## C: Premium/Discount auf höherem Zeitrahmen

Der heutige Discount-★ prüft, ob der Limit-Einstieg auf der günstigen Seite der 50-%-Linie der letzten ca. 250 Minuten liegt (Long unter, Short über der Mitte). Test: andere Spannen für die Mitte. „richtig“ = günstige Seite, „falsch“ = ungünstige Seite. Summe beider Gruppen = Grundlinie.

| Chart | Spanne für die Mitte | richtig: Signale · R · R je Signal | falsch: Signale · R · R je Signal |
|---|---|---|---|
| M5 | 250 Min. (aktuell) | 154 · +124,4 R · 0,81 | 144 · +70,2 R · 0,49 |
| M5 | 24 Stunden | 75 · +58,9 R · 0,79 | 223 · +135,6 R · 0,61 |
| M5 | 5 Tage | 101 · +84,8 R · 0,84 | 197 · +109,8 R · 0,56 |
| M5 | Vortag (Hoch/Tief) | 66 · +81,1 R · 1,23 | 232 · +113,5 R · 0,49 |
| M2 | 250 Min. (aktuell) | 108 · +75,8 R · 0,70 | 90 · +56,7 R · 0,63 |
| M2 | 24 Stunden | 38 · −22,5 R · −0,59 | 160 · +155,0 R · 0,97 |
| M2 | 5 Tage | 68 · +27,0 R · 0,40 | 130 · +105,6 R · 0,81 |
| M2 | Vortag (Hoch/Tief) | 34 · +26,6 R · 0,78 | 164 · +106,0 R · 0,65 |

→ Auf M5 ist die günstige Seite bei jeder Spanne besser (der heutige ★ hat also einen Wert), die längeren Spannen sind aber nicht klar besser als die 250 Minuten, und es bleiben weniger Signale. Auf M2 ist das Bild gemischt, bei 24 Stunden und 5 Tagen sogar umgekehrt. **Keine Änderung:** der ★ bleibt bei der Spanne von ca. 250 Minuten. Als harter Filter wäre es schlecht, weil auch die ungünstige Seite im Plus liegt (z. B. M5: +70 bis +136 R).

## G: Trade-Management (Teilgewinn, SL nachziehen)

Gold, 1.4.2-Logik, nur Signale mit H1-Trend, aggressiver und Limit-Einstieg als getrennte Trades, vor Kosten (Teilverkäufe würden zusätzlich Spread kosten). „Größter Rückgang“ = größter Rückgang der laufenden R-Summe in der Reihenfolge der Trade-Enden. Schwelle = Gewinn in R, ab der die Regel greift. Teilgewinn = 50 % der Position, der Rest läuft zum Ziel (SL unverändert, außer bei „+ BE“).

| Regel | M5 Summe | M5 größter Rückgang | M2 Summe | M2 größter Rückgang |
|---|---|---|---|---|
| **fester SL/TP (aktuell)** | **+194,6 R** | 35,0 R | **+132,6 R** | 17,6 R |
| Teilgewinn bei +1 R | +138,0 R | 26,1 R | +68,9 R | 16,3 R |
| Teilgewinn bei +1 R, Rest mit Break-even | +88,2 R | 22,9 R | +30,8 R | 22,8 R |
| SL nachziehen (5-Kerzen-Tief/-Hoch) ab +1 R | +82,8 R | 28,7 R | +45,0 R | 20,9 R |
| Teilgewinn bei +2 R | +169,6 R | 30,1 R | +88,1 R | 18,7 R |
| SL nachziehen (10 Kerzen) ab +2 R | +144,8 R | 27,4 R | +97,8 R | 22,0 R |

→ Jede Regel kostet mehr Ergebnis, als sie an Rückgang spart: M5 −25 bis −112 R für 5 bis 12 R weniger Rückgang, auf M2 kein Vorteil beim Rückgang. Der feste SL/TP bleibt. Passt zum früheren Test „Break-even bei +1 R“ (entfernt in 1.4.2).

## Noch offen

- Nichts mehr aus der ICT-Recherche. Offene Punkte stehen in den Issues (#8 bis #14).
