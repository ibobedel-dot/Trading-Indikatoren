# Ibo IFVG-CISD HTF – Versionen und Details

[← zurück zur Übersicht](README.md)

## Ibo IFVG-CISD HTF 1.2.1 (aktuell – in Test)

Datei: `ibo-ifvg-cisd-htf-1.2.1.pine` · Basis HTF 1.2 · Charts M15, H1, H2, H4 · 31 Einstellungen · gebaut 24.12.2026 (Issue #34 Punkte 17 und 18, wie LTF 1.7.3) · TradingView „Ibo IFVG-CISD HTF 1.2.1“

**Neu gegenüber 1.2 (nur Anzeige, keine Signalregel geändert)**
- **Schalter „Graue Signale“** (Gruppe Trend-Filter, ersetzt „Gegen-Trend-Signale“, #34 Punkt 17): „anzeigen“ (Standard) oder „ausblenden“. Gilt für alle grauen Signale: gegen den Trend, nicht in der HTF-FVG, gegen USDX, außerhalb der Handelszeit, H1 mit Sweep. Ausgeblendet: kein Label, kein Dreieck, kein IFVG-Rahmen, keine SL/TP/Limit-Linien, keine CISD-Linie, keine HTF-FVG-Zone, keine Preisschilder und kein Plan in der Tabelle. Die Signale werden intern weiter berechnet und gezählt, deshalb bleiben blaue Signale, Alarme und Statistik gleich.
- **Graue Signale bleiben nach dem Abschluss grau** (#34 Punkt 18). Das Ergebnis steht weiter als ✓/✗ im Label-Text. Grün/Rot nach dem Ergebnis nur für blaue Signale.
- Unterschied zu 1.2 „ausblenden“: Dort wurden Gegen-Trend-Signale gar nicht erzeugt, ein verstecktes Long konnte also auf derselben Kerze ein Short durchlassen. In 1.2.1 werden graue Signale immer erzeugt und nur nicht gezeichnet, so gilt für beide Stellungen die Signalliste von 1.2 mit „grau markieren“ (Standard).
- Dreiecke im Stil-Menü heißen jetzt „Graues Signal LONG / SHORT“ (wie LTF 1.7.3). Alarme laufen weiter über „Any alert() function call“, daran ändert sich nichts.

**Kontrolllauf 1.2.1 (24.12.2026, Gold PEPPERSTONE:XAUUSD, Standard, vor Kosten, Datenfenster):** 1.2 und 1.2.1 (beide Stellungen) gleich.

| Chart | Zeitraum | Signale | Alarm-Signale | Tabelle aggressiv | Tabelle Limit |
|---|---|---|---|---|---|
| M15 | ≈ 326 Tage | 865 | 81 | +65,8 R | +86,3 R |
| H1 | ≈ 1.452 Tage | 1.012 | 141 | +53,6 R | +50,8 R |

## Ibo IFVG-CISD HTF 1.2

Datei: `archiv/ibo-ifvg-cisd-htf-1.2.pine` · Basis HTF 1.1.1 · Charts M15, H1, H2, H4 · 31 Einstellungen · gebaut 18.12.2026 (Issue #34 Punkte 1–3, 7–12, 14) · TradingView „Ibo IFVG-CISD HTF 1.2“

**Neu gegenüber 1.1.1 (Nummern wie in Issue #34)**

| Punkt | HTF 1.2 |
|---|---|
| 1 · Einstellungen wie LTF | Gruppen Profil · Setup · Trend-Filter · Handelszeiten · Alarme · Anzeige · Lot-Rechner, gleiche Namen wie LTF 1.7.2 |
| 2 · Handelszeiten | zwei Fenster, deutsche Zeit, Standard aus (08–12 und 14–22 vorbelegt), außerhalb grau ohne Alarm |
| 3 · Take Profit | „Swing“ (Standard) oder fester RR 2,0 / 2,5 / 3,0 je Einstieg. Test auf HTF steht noch aus |
| 7 · RE10026 | IFVG-Rahmen, CISD-Linie, HTF-FVG-Zone, Struktur- und ZigZag-Linien beginnen höchstens 4.900 Kerzen zurück (nur Zeichnung) |
| 8 · CISD-Linie | „CISD-Linie verlängern (Kerzen)“, Standard 10 |
| 9 · IFVG-Rahmen | „IFVG-Rahmen verlängern (Kerzen)“, Standard 10 |
| 10 · weniger Einstellungen | 40 → 31: Profil „manuell“ und „Manuelle Werte“ gestrichen; fest: Sweep-Pflicht aus, 10 Kerzen bis zur Inversion, Entry an der Kante, Mindest-SL 0,5 × ATR, Historie 50; gestrichen: „Gründe im Label“, „Sweep markieren“ (SSL/BSL-Linie), „Long/Short aufteilen“. Struktur, HH/HL und ZigZag bleiben (am Ende von „Anzeige“) |
| 11 · Statistik | Schalter „Statistik in der Tabelle“ (Zeilen „Statistik“ und „Long / Short“), Standard an |
| 12 · H4-Expansion | H4-Profil: nur H4-FVGs, deren 3. Kerze über dem Hoch (Short: unter dem Tief) der 2. Kerze schließt, fest ohne Schalter. Sonst grau („nicht in H4-FVG mit Expansion“) |
| 14 · H1-Profil neu | keine Stufen mehr, Alarm sofort auf der Signal-Kerze, Signale mit Sweep grau ohne Alarm; „Alarme ab Stufe“ gilt im H1-Profil nicht |

- **Alarme wie LTF 1.7** (meine Wahl, passt zu Punkt 1): Plan und aggressiver Einstieg in einer Nachricht, „nahe Limit“ Standard aus, „gefüllt / ungültig“ bleibt, die alten alertcondition()-Bedingungen sind weg → im Alarm „Any alert() function call“ wählen. Bestehende Alarme von 1.1 / 1.1.1 neu anlegen.
- **Tabelle:** Kommt der Plan-Alarm erst nachträglich (M15, Stufe steigt durch neue FVG), zählt der aggressive Einstieg dieses Signals nicht mehr in der Tabelle (live nicht handelbar). Limit zählt weiter.

**Kontrolllauf 1.2 (18.12.2026, Gold PEPPERSTONE:XAUUSD, Standard, vor Kosten, Datenfenster „Tabelle“)**

| Profil | Zeitraum | Alarm-Signale | aggressiv / Limit | Vergleich |
|---|---|---|---|---|
| M15 | 319 Tage | 80 | +57,7 / +72,0 R | = 1.1.1 (80); aggressiv −4,2 R durch nachträgliche Alarme |
| H1 (Standard, ohne USDX) | 4 Jahre | 140 | +54,6 / +51,8 R | = Test Punkt 14 „nur ohne Sweep“ (140 Sig) |
| H1, USDX Woche (nur Test) | 4 Jahre | 77 | +49,3 / +36,0 R | siehe unten |
| H2 | 7 Jahre | 68 | +30,0 / +32,5 R | = 1.1.1 |
| H4 | 13 Jahre | 87 | +40,7 / +58,1 R | Test Punkt 12: 82 Sig (5 mehr, Ursache noch nicht geprüft) |

- **H1 ohne USDX (Ibo 18.12.2026):** Netto-Test nach Punkt 14 (Gold H1, 01.02.2023–18.12.2026, Kosten 0,225 $, Hälften ab 01.01.2025, Testkopie „Test HTF 1.2 netto“): ohne USDX 140 Sig +103 R (+45/+58), DD 26 · mit USDX-Woche 77 Sig +84 R (+17/+67), DD 14. USDX hilft auf H1 nur in der 2. Hälfte → im H1-Profil aus. USDX-Bestätigung gilt damit nur noch für M15 und H2. Kontrolle M15 mit derselben Testkopie: 80 Sig +128 R netto, DD 8 (USDX-Test: +132 R, DD 9; Unterschied = nachträgliche Alarme ohne aggressiven Einstieg).

## Ibo IFVG-CISD HTF 1.1.1

Datei: `ibo-ifvg-cisd-htf-1.1.1.pine` · Basis HTF 1.1 · Charts M15, H1, H2, H4 · 40 Einstellungen · gebaut 17.12.2026 (Issue #34 Punkt 15) · TradingView „Ibo IFVG-CISD HTF 1.1.1“

**Neu gegenüber 1.1**
- **USDX-Bestätigung** (Gruppe Trend-Filter, Standard an): Ein Gold-Signal zählt nur, wenn der Trend von PEPPERSTONE:USDX (gleiche Trend-Logik, abgeschlossene Kerze) in die Gegenrichtung zeigt. Gold Long → USDX abwärts, Gold Short → USDX aufwärts. Sonst grau ohne Alarm, Hinweis „gegen USDX“ im Tooltip und in der Tabelle.
- **USDX-Zeitrahmen je Profil** (aus dem Test): M15 → Tag · H1 → Woche · H2 → Tag · H4 → aus (dort war jede USDX-Variante schlechter) · manuell → Tag (meine Wahl).
- **Tabelle:** Trend-Zeile zeigt zusätzlich den USDX-Trend und „→ Gold nur Long / nur Short“.
- **„USDX ✓“** im Label, im Plan-Alarm, in der Plan-Zeile und im Tooltip, wenn der USDX bestätigt (nur Anzeige, Signale unverändert).
- Mit Schalter aus (und im H4-Profil) gibt 1.1.1 genau die Signale von 1.1.

**Test (17.12.2026, Gold, netto Razor, Alarme ab A, Testkopie „Test HTF 1.1 USDX-Filter“), Hälften in Klammern**

| Profil | Zeitraum | ohne USDX | mit USDX-Bestätigung |
|---|---|---|---|
| M15 (USDX Tag) | 319 Tage | 97 Sig +123 R, DD 15 | **80 Sig +132 R (+90/+42), DD 9** |
| H1 (USDX Woche) | 4 Jahre | 212 Sig +66 R, DD 60 | **121 Sig +102 R (+30/+72), DD 13** |
| H2 (USDX Tag) | 7 Jahre | 96 Sig +68 R | 68 Sig +61 R (+39/+22), DD 14 |
| H4 | 13 Jahre | 129 Sig +93 R | aus (alle USDX-Varianten schlechter) |

- Vorsicht H1: beste von vier Varianten und mit der alten H1-Auswertung gerechnet (bekannter Look-ahead, #34 Punkt 14) → nach Punkt 14 neu prüfen.
- Gegenprobe M15 mit TVC:DXY statt USDX: 76 Sig +110 R (+68/+42), DD 18, die aussortierten Signale +13 R.
- Verworfen: ab Stufe B mit USDX (M15 nur +7 R mehr, H1 1. Hälfte negativ), USDX direkt traden (M15 −23 R).

**Kontrolllauf 1.1.1 (17.12.2026, Gold, vor Kosten, Datenfenster):** M15 80 Alarm-Signale (aggressiv +61,9 R, Limit +72,0 R; Schalter aus 97 Signale) · H1 121 Signale (+69,3 / +35,4 R) · H2 68 Signale (+30,0 / +32,5 R) · H4 129 Signale (unverändert). Signalzahlen genau wie im Test.

## Ibo IFVG-CISD HTF 1.1

Datei: `ibo-ifvg-cisd-htf-1.1.pine` · Basis HTF 1.0 · Charts M15, H1, H2, H4 · 39 Einstellungen · gebaut 13.12.2026 (Issue #14)

**Was neu ist (Nummern wie in der Sammelliste in Issue #14)**

| Punkt | HTF 1.1 |
|---|---|
| 1 · H1-Profil | FVG-Mindestgröße 0,15 statt 0,3 × ATR |
| 2 · M15-Profil | eigenes Profil (Auto bis M15): FVG 0,2 × ATR, Limit 12 Kerzen, Trend Tag |
| 17 · HTF-FVG-Regel (fest) | Signal nur, wenn das Extrem der Bewegung (20 Kerzen) eine offene FVG in Signalrichtung erreicht hat (Docht darf durchstechen; ungültig erst bei Schluss jenseits der fernen Kante). **M15 → H4-FVG · H1 → keine · H2 → Tages-FVG · H4 → H4-FVG**. Sonst grau ohne Alarm. Auslösende Zone zuschaltbar (hellblau). Profil „manuell“: Regel wählbar (Aus / H4 / Tag). |
| 18 · Stufen statt Sterne | A+ = 2 oder mehr Bestätigungen, A = 1, B = 0. **M15:** Disc/Prem, neue FVG · **H1:** neue FVG · **H2, H4, manuell:** Sweep, Disc/Prem, RSI (35/65 in 10 Kerzen). Displacement und BPR keine Bestätigung mehr. |
| 19 · Alarme | „Alarme ab Stufe“ B / **A** / A+ (A+ ≈ ein Drittel weniger Alarme). Kommt die neue FVG erst nach dem Signal, wird der Plan-Alarm nachgeholt, solange das Limit noch wartet. |
| 20 · Einstieg | Limit-Einstieg in der Anleitung als empfohlener Einstieg (im Test auf M15, H2, H4 besser). |
| 7 – 9 · Tabelle | Statistik (Anzahl, Trefferquote, R je Einstieg; nur Alarm-Signale, vor Kosten), Long/Short (Aufteilung nach Einstieg zuschaltbar), Tabelle ein-/ausschaltbar |
| 10 · Trendstreifen | am unteren Rand (grün / rot / leer) |
| 11 · Label | kurz („LONG A+ 1.8“), Gründe im Tooltip und in der Plan-Zeile, zuschaltbar im Label |
| 12 · Sweep | gepunktete SSL-/BSL-Linie am abgeholten Level |
| 13 · CISD | schwarze Linie auf der Eröffnung der mittleren FVG-Kerze, Stärke 1–3 (Schrift wächst mit) |
| 14 · Lot-Rechner | in der Plan-Zeile (Depot, Risiko %, Kontraktgröße Auto) |
| 15 · Struktur | HH / HL / LH / LL an den Pivots (Pivot 5) und ZigZag-Linie, beide zuschaltbar (Standard aus) |
| Trend-Filter | zusätzlich „H1“ wählbar; Auto: M15/H1/H2 → Tag, H4 → Woche |
| Weggelassen | Killzones (bewusst), News-Filter (Wirtschaftskalender) |

**Tests 13.12.2026 (Gold, netto: Spread 0,15 $, Schlupf aggressiv 0,075 $; nur Signale mit Trend; TV „Test HTF HTF-FVG“)**

R pro Signal in HTF-FVG / außerhalb:

| Chart | H1-FVG | H2-FVG | H4-FVG | Tages-FVG |
|---|---|---|---|---|
| M15 (313 T., FVG 0,2) | 0,55 / 0,11 | −0,13 / 0,46 | **1,29 / −0,11** (110 Sig., Hälften 1,98 / 0,78) | 0,24 / 0,28 |
| H1 (3,9 J., FVG 0,15) | – | 0,23 / 0,31 | 0,16 / 0,36 | 0,18 / 0,30 → **keine Regel** |
| H2 (6,9 J.) | – | – | 0,31 / 0,32 | **0,64 / 0,10** (100 Sig., 0,70 / 0,57) |
| H4 (14 J.) | – | – | **0,65 / −0,29** (170 Sig., 0,24 / 1,12) | 0,44 / 0,20 |

Stufen (in der Zone, R pro Signal A+ / A / B): M15 1,86 / 0,70 / 1,10 · H2 0,90 / 0,18 / −1,0 · H4 0,76 / 0,70 / 0,17. Auf H1 wirken Sweep, Disc/Prem, RSI und Displacement umgekehrt, nur „neue FVG“ hilft (0,46 / 0,05).

Weitere Ideen getestet und **verworfen**: Tag und Woche gleicher Trend (schadet auf M15/H2/H4), Killzone-Filter (M15 0,07 / 2,36 R pro Signal), RR 2,0 statt 1,5 (M15 +7 R, H2 −12 R, H4 −14 R). Frische Zone (erste Berührung) nur auf M15 besser – beobachten.

Fairer Vergleich (gleicher Zeitraum 01.02.2023 – 11.12.2026, netto, Alarm ab A, H1 im Test gerechnet):

| Chart | Signale/Jahr | R/Jahr | R/Signal | max. Rückgang | 2023–24 / 2025–26 |
|---|---|---|---|---|---|
| H1 1.0 / 1.1 | 73 / 61 | 21 / 27 | 0,29 / 0,45 | 57 R / 54 R | −23 / +106 · −5 / +109 |
| H2 1.0 / 1.1 | 37 / 14 | 26 / 8 | 0,70 / 0,59 | 20 R / 12 R | +43 / +57 · +10 / +23 |
| H4 1.0 / 1.1 | 15 / 8 | 18 / 12 | 1,18 / 1,55 | 10 R / 5 R | +37 / +33 · +26 / +20 |

H2 über 6,9 Jahre: 1.0 +81 R (Rückgang 50 R) · ohne FVG-Regel +93 R (Rückgang 32 R, 2020–22 ±0) · mit Tages-FVG +68 R (Rückgang 13 R, beide Phasen ≈ +35 R) → Tages-FVG bleibt.

**Kontrolle des fertigen Indikators** (Alarm-Signale ab A, Tabelle vor Kosten, Stand 11.12.2026):

| Chart | Alarm-Signale | aggressiv | Limit | Test (netto) |
|---|---|---|---|---|
| M15 | 95 | +58,8 R | +68,4 R | 95 Sig., +125,6 R |
| H1 | 212 | +47,8 R | +19,8 R | 237 Sig., +109 R |
| H2 | 96 | +33,1 R | +36,7 R | 96 Sig., +68,2 R |
| H4 | 144 | +45,0 R | +64,1 R | 144 Sig., +106,1 R |

M15, H2 und H4 stimmen mit dem Test überein. **H1 weicht ab:** Der Test hat die Bestätigung „neue FVG“ auch dann gezählt, wenn sie erst kam, nachdem das Limit schon gefüllt war. Der Indikator kann den Plan-Alarm dann nicht mehr senden (das Limit wäre schon vorbei). Realistisch bringt die Stufe auf H1 deshalb nur etwa halb so viele Alarme bei ähnlichem R pro Signal: ab A 212 Signale ≈ +68 R, ab B (alle mit Trend) 454 Signale ≈ +131 R (beides vor Kosten).

## Ibo IFVG-CISD HTF 1.0

Datei: `archiv/ibo-ifvg-cisd-htf-1.0.pine` · Basis 1.4.2 · Charts H1, H2, H4 · 24 Einstellungen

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
