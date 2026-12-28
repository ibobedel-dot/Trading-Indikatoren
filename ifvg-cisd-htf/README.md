# Ibo IFVG-CISD HTF

Gleiches Umkehrsignal wie **IFVG-CISD 1.4.2** (Inversion Fair Value Gap + CISD), angepasst für die höheren Zeitrahmen **M15, H1, H2 und H4** (Pine Script v6).
**Status:** 1.0 in Nutzung, **1.2.1 in Test** (Gold) · aktuelle Version **1.2.1**

| Datei | Wofür |
|---|---|
| [`ibo-ifvg-cisd-htf-1.2.1.pine`](ibo-ifvg-cisd-htf-1.2.1.pine) | **Der Indikator** (in TradingView „Ibo IFVG-CISD HTF 1.2.1“) |
| [`archiv/`](archiv/) | ältere Versionen 1.0, 1.1, 1.1.1 und 1.2 |
| [`tests.md`](tests.md) | Tests auf Gold für 1.0 (Trend-Filter, Limit-Dauer, RR, Long/Short) |
| [`versionen.md`](versionen.md) | alle Einstellungen, Änderungen und Tests je Version |

## So funktioniert es (Long, Short spiegelverkehrt)
1. Eine bärische FVG wird gemerkt (ab Mindestgröße, nicht über die Wochenend-Lücke).
2. **Signal:** Eine Kerze schließt über der FVG-Oberkante und über der Eröffnung ihrer mittleren Kerze (CISD), innerhalb von 10 Kerzen. Das ist der **aggressive Einstieg** (steht im Plan-Alarm mit drin).
3. **Plan:** Limit an der IFVG-Kante beim Rücklauf, mit Alarmen „Plan“ · „gefüllt / ungültig“ (· „nahe“ zuschaltbar). Im TradingView-Alarm „Any alert() function call“ wählen. **Empfohlen ist der Limit-Einstieg** – er war im Test auf allen Charts besser als der aggressive.
4. **SL** unter dem Tief der Bewegung (20 Kerzen), **TP** am nächsten Swing (Mindest-RR 1,5, Standard) oder fest RR 2,0 / 2,5 / 3,0.
5. **Trend-Filter und HTF-FVG:** Ein Signal braucht den Trend (Auto: M15/H1/H2 → Tag, H4 → Woche) und – je nach Profil – eine offene FVG des höheren Zeitrahmens, die das Extrem der Bewegung erreicht hat. Sonst grau ohne Alarm.
6. **USDX-Bestätigung** (neu in 1.1.1, Standard an, für Gold gedacht): Ein Gold-Signal zählt nur, wenn der Trend von PEPPERSTONE:USDX in die Gegenrichtung zeigt (Gold Long → USDX abwärts), sonst grau ohne Alarm („gegen USDX“). USDX-Zeitrahmen automatisch je Profil: **M15 Tag · H2 Tag · H1 und H4 aus** (H1 aus seit 1.2). Die Tabelle zeigt den USDX-Trend. Bestätigte Signale tragen „USDX ✓“ im Label, im Alarm und in der Plan-Zeile.
7. **Setup-Stufe:** A+ (2 oder mehr Bestätigungen), A (1), B (0). Alarme Standard ab A (wählbar B / A / A+). Im H1-Profil gibt es keine Stufen (siehe Tabelle).
8. **Handelszeiten** (neu in 1.2, Standard aus): zwei Fenster in deutscher Zeit, Signale außerhalb grau ohne Alarm.
9. **Graue Signale** (neu in 1.2.1, nur Anzeige): Schalter „Graue Signale“ in der Gruppe Trend-Filter (ersetzt „Gegen-Trend-Signale“), „anzeigen“ (Standard) oder „ausblenden“. Gilt für alle grauen Signale, egal aus welchem Grund (gegen den Trend, nicht in der HTF-FVG, gegen USDX, außerhalb der Handelszeit, H1 mit Sweep). Ausgeblendet erscheinen kein Label, kein Dreieck, kein Rahmen, keine Linien und keine Preisschilder. Graue Signale bleiben auch nach dem Abschluss grau, das Ergebnis steht als ✓/✗ im Text. Grün/Rot gibt es nur noch für blaue Signale. Blaue Signale, Alarme und R sind gleich wie in 1.2.

| Profil (Auto) | FVG-Mindestgröße | Limit gültig | HTF-FVG-Regel | Bestätigungen |
|---|---|---|---|---|
| **M15** (bis M15) | 0,2 × ATR | 12 Kerzen | H4-FVG | Disc/Prem, neue FVG |
| **H1** | 0,15 × ATR | 12 Kerzen | keine | keine Stufen: Alarm sofort, Signale mit Sweep grau |
| **H2** | 0,3 × ATR | 8 Kerzen | Tages-FVG | Sweep, Disc/Prem, RSI |
| **H4** (ab H3) | 0,3 × ATR | 6 Kerzen | H4-FVG mit Expansions-Kerze | Sweep, Disc/Prem, RSI |

*Neue FVG* = neue FVG in Signalrichtung auf der Signal-Kerze oder den 2 Kerzen danach (kommt sie später, wird der Plan-Alarm nachgeholt, solange das Limit noch wartet). *RSI* = RSI(14) war in den letzten 10 Kerzen unter 35 (Long) bzw. über 65 (Short). *Expansions-Kerze* = die 3. Kerze der H4-FVG schließt über dem Hoch der 2. Kerze (Short: unter dem Tief).

**Anzeige:** lila Rahmen um die IFVG (Linienart, Stärke, nach rechts verlängerbar) · kurzes Label („LONG A+ 1.8“), Gründe im Tooltip · schwarze CISD-Linie (verlängerbar) · HTF-FVG-Zone (zuschaltbar) · Trendstreifen · Struktur BOS/CHoCH · HH/HL/LH/LL und ZigZag (zuschaltbar, Standard aus) · Tabelle mit Plan, Lot-Rechner, Statistik und Long/Short (ein-/ausschaltbar).

## Ergebnisse 1.1 (Gold, netto mit Kosten, Alarm-Signale ab A)
| Chart | Zeitraum | Signale | Ergebnis | zum Vergleich 1.0 |
|---|---|---|---|---|
| M15 | ≈ 313 Tage | 95 | +126 R | 400 Signale, +110 R |
| H1 | ≈ 3,9 Jahre | 212 | ≈ +68 R (vor Kosten) | 283 Signale, +79 R |
| H2 | ≈ 6,9 Jahre | 96 | +68 R | 257 Signale, +81 R |
| H4 | ≈ 14 Jahre | 144 | +106 R | 268 Signale, +83 R |

Gleicher Zeitraum 2023–2026: H4 hat die saubersten Signale (kleinster Rückgang), H1 die meisten R, aber auch den größten Rückgang (Details in `versionen.md`). Die Regeln wurden auf denselben Daten ausgesucht, die Werte sind eher optimistisch. Nur auf Gold getestet.

Offene Ideen (u. a. Silber/Indizes): [`../fuer-spaeter.md`](../fuer-spaeter.md)
