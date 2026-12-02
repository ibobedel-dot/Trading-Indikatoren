# Ibo FVG-Zone

Fortsetzungs-Strategie im Trend: **HTF-FVG als Zone, Einstieg auf kleinem Zeitrahmen** (Mitte-Strategie).
Gegenstück zum IFVG-CISD (Umkehr). Getestet auf Gold (PEPPERSTONE:XAUUSD), Stand 01.12.2026.

| Datei | Status |
|---|---|
| `ibo-fvg-zone-1.0.pine` | **aktuell** – in TradingView „Ibo FVG-Zone 1.0“ |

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

## Entstehung

Beobachtung Gold H1 ab 09.11.2026 – Abwärtstrend, FVGs entstehen, Preis läuft in die FVG zurück, dann geht es weiter abwärts. Daraus die folgenden Tests.

## Tests

Alle Zahlen vor Kosten (Spread/Kommission), Trades ohne Zeitbegrenzung, R = Vielfaches des Risikos.
„1. / 2. Hälfte“ = Prüfung gegen Zufallstreffer (H1 geteilt am 15.12.2024, H4 am 01.09.2019).

### 1. Einfache Trend-FVG (FVG und Einstieg auf demselben Zeitrahmen)

Bärische FVG im Tages-Abwärtstrend (bullisch im Aufwärtstrend), Limit an der Kante beim Rücklauf (max. 24 Kerzen).

| Test (Gold H1, ≈ 4 Jahre) | Trades | Ergebnis | 1. / 2. Hälfte |
|---|---|---|---|
| nur 09.11.–01.12.2026, SL knapp hinter FVG, RR 2 | 13 | +9 R | – |
| ganze Historie, SL knapp hinter FVG, RR 2 | 623 | −13 R | −8 / −5 |
| Einstieg an der Mitte | 268 | −40 R | −22 / −18 |
| nur Displacement-FVGs | 405 | +16 R | +8 / +8 |
| nur erste 2 FVGs nach BOS | 430 | −27 R | – |
| nur Premium/Discount | 162 | −33 R | – |
| **SL hinter dem Swing (10 Kerzen), RR 2** | 856 | **+183 R** | +131 / +52 |
| SL Swing, RR 1,5 / **RR 3** | 831 / 874 | +133 / **+295 R** | RR 3: +164 / +131 |
| TP am Swing-Tief | 96 | +19 R | – |

Gegenprobe SL Swing, RR 3: Gold H4 (14 Jahre) +75 R (1. Hälfte −32), Silber H1 +101 R (1. Hälfte −50), NAS100 H1 −19 R.
→ Wirkt vor allem in starken Trendphasen; einfache Version allein ist kein robuster Vorteil.

### 2. HTF-FVG als Zone, Einstieg auf kleinerem Chart

| FVG aus | Einstieg (H1-Chart) | Trend | Trades | Ergebnis | pro Trade | 1. / 2. Hälfte |
|---|---|---|---|---|---|---|
| H2 | Limit, Swing-SL, RR 3 | Tag | 465 | +124 R | 0,27 R | +37 / +87 |
| H4 | Limit, Swing-SL, RR 3 | Tag | 274 | +111 R | 0,41 R | +25 / +86 |
| H4 | Limit, Swing-SL, RR 3 | Tag + Woche | 195 | +118 R | 0,61 R | +32 / +86 |
| H4 | LTF-Bruch (Schluss unter Tief / über Hoch der letzten 5 Kerzen), SL über Extrem seit Berührung, RR 3 | Tag | 146 | +74 R | 0,51 R | +15 / +59 |
| H4 | LTF-Bruch | Tag + Woche | 105 | +67 R | 0,64 R | +16 / +51 |
| Tag | Limit, Swing-SL, RR 3 | Woche | 69 | +101 R | 1,46 R | +45 / +56 |

Einstieg auf kleinerem Zeitrahmen (H4-FVG, LTF-Bruch, Tagestrend):

| Einstieg | Daten | Trades | Ergebnis | pro Trade | gleicher Zeitraum 16.08.–01.12. |
|---|---|---|---|---|---|
| M5 (Bruch 5 Kerzen = 25 Min.) | ≈ 107 Tage | 18 | +2 R | 0,11 R | +2 R |
| M5 (Bruch 12 Kerzen = 1 Std.) | ≈ 107 Tage | 18 | +6 R | 0,33 R | +6 R |
| M10 (Bruch 5 = 50 Min.) | ≈ 205 Tage | 35 | +17 R | 0,49 R | +10 R |
| M15 (Bruch 5 = 75 Min.) | ≈ 334 Tage | 47 | +21 R | 0,45 R | +6 R |

→ Bruch-Länge ≈ 1 Stunde passt am besten; M10/M15 bevorzugt.
Gegenprobe: NAS100 H1 (H4-FVG, Tag+Woche) −1 R; Tages-FVG −12 R. Silber H1 +68 R (1. Hälfte −17).

### 3. Statistik: welche FVGs werden angelaufen und halten?

„Hält“ = nach dem Anlaufen Reaktion ≥ 1 × ATR, bevor eine Kerze jenseits der FVG schließt.

| Merkmal | Tag (14 J.) | H4 (14 J.) | H1 (4 J.) |
|---|---|---|---|
| angelaufen (innerhalb 20 Kerzen) | 83 % | 84 % | 83 % |
| hält – alle | 45 % | 48 % | 45 % |
| klein (< 0,5 × ATR) | 39 % | 41 % | 38 % |
| mittel (0,5–1 × ATR) | 52 % | 55 % | 53 % |
| **groß (> 1 × ATR)** | **67 %** | **65 %** | **68 %** |
| **Berührung nur bis zur Mitte** | **64 %** | **66 %** | **65 %** |
| Preis läuft über die Mitte (50 %) | 34 % | 35 % | 32 % |
| mit / ohne Displacement | 50 / 40 % | 53 / 43 % | 52 / 40 % |
| mit / gegen Trend | 45 / 45 % | 49 / 47 % | 46 / 43 % |
| in offener FVG des höheren Zeitrahmens | 31 % (26) | 45–50 % | 51 % (65) |
| schnell (≤ 3 Kerzen) / spät angelaufen | 44 / 48 % | 48 / 48 % | 43 / 48 % |

Nur FVGs ab 0,5 × ATR: H4 58 % (mit Trend 60 %), Tag 56 % (mit Trend 60 %, gegen 51 %).
→ Größe und die **Mitte (50 %)** sind die wichtigsten Merkmale.

### 4. Mitte-Strategie (beste Variante)

Regeln (Long, Short spiegelverkehrt):
1. Zone: bullische **H4-FVG ≥ 0,5 × ATR** in Richtung Tagestrend (optional Tag + Woche).
2. Preis läuft innerhalb von 12 H4-Kerzen (2 Tage) in die FVG.
3. **Mitte-Filter:** läuft der Preis durch die Mitte der FVG → Zone ungültig.
4. Einstieg: Schluss über dem Hoch der letzten 5 Kerzen (LTF-Bruch).
5. SL: knapp unter dem Tiefpunkt seit der Berührung. TP: RR 3.

| Variante (Gold, H1-Chart, ≈ 4 Jahre) | Trades | TP / SL | Ergebnis | pro Trade | 1. / 2. Hälfte | Long / Short |
|---|---|---|---|---|---|---|
| Limit an der Kante, SL an der Mitte | 125 | 39 / 86 | +31 R | 0,25 R | +10 / +21 | – |
| Mitte-Filter + LTF-Bruch (FVG ≥ 0,3) | 76 | 31 / 45 | +48 R | 0,63 R | +9 / +39 | +35 / +13 |
| **Mitte-Filter + LTF-Bruch (FVG ≥ 0,5)** | 55 | 23 / 32 | +37 R | **0,67 R** | +16 / +21 | +28 / +9 |
| **… + Tag und Woche gleichgerichtet** | 39 | 19 / 20 | +37 R | **0,95 R** | +13 / +24 | +31 / +6 |
| Einstieg M15 (≈ 334 Tage) | 21 | 8 / 13 | +11 R | 0,52 R | – | – |
| Gegenprobe Silber H1 | 46 | 12 / 34 | +2 R | ≈ 0 | – | – |
| Gegenprobe NAS100 H1 | 68 | 16 / 52 | −4 R | ≈ 0 | – | – |

**Einordnung:** bisher beste Variante, aber nur auf Gold, wenige Trades (≈ 10–20 pro Jahr), ohne Kosten. Erst beobachten bzw. klein traden.

## Plan Indikator „Ibo FVG-Zone 1.0“ (Gold)

Wird Schritt für Schritt besprochen – gebaut erst nach „bauen“.

**Schritt 1 – Grundaufbau (entschieden)**
- Zone: H4-FVG ≥ 0,5 × ATR (H4); zusätzlich Tages-FVGs als zweite, stärkere Zone
- Trend: Standard **Tag + Woche** gleichgerichtet, umschaltbar auf nur Tag
- Einstiegs-Chart: M10 / M15 (auch H1; M5 mit längerem Bruch)
- Zone gültig: 12 H4-Kerzen (2 Tage) nach Entstehen
- Läuft auf allen Märkten, Tabelle zeigt außer bei Gold den Hinweis „nicht getestet“

**Schritt 2 – Einstieg / Ausstieg (entschieden)**
- Zone aktiv, sobald der Preis in die FVG läuft (Docht reicht)
- Mitte-Filter: Berührung der Mitte (50 %) → Zone ungültig (grau), kein Einstieg mehr
- Bruch: Long = Schluss über dem Hoch der letzten 5 Kerzen (M5: 12), Short umgekehrt
- **Einstieg Mischform:** sofort auf Kerzenschluss möglich **und** Limit am Bruch-Niveau für den Rücklauf – Entscheidung nach Test
- SL: jenseits des Extrems seit der Berührung (+ 0,1 × ATR) · Mindest-SL 0,3 × ATR (H1), kleinere verworfen (wird mitgetestet)
- TP: RR 3 Standard, einstellbar · ein Trade pro Zone

**Schritt 3 – Anzeige (entschieden)**
- Zonen als **dünne Linien** (Ober-/Unterkante, keine Füllung – Nephew-Sam-FVG-Indikator bleibt sichtbar): grün Long, rot Short
- Tageszone: dickere, kräftigere Linien
- Mitte: dünne gestrichelte Linie bei 50 %
- Zonen gegen den Trend: grau und dünn (nur Info)
- Ungültige Zone: grau, endet
- Einstieg: Dreieck + Entry/SL/TP-Linien mit Preisschildern; Ergebnis-Label (blau läuft, grün TP, rot SL)
- Tabelle: Status, Trend T/W, aktuelle Zone, Trefferquote/R bisher, Hinweis bei anderen Märkten
- Historie: letzte ca. 20 Zonen

**Schritt 4 – Alarme (entschieden)** – alle einzeln schaltbar, für H4- und Tages-Zonen
1. Neue Zone (an) · 2. Preis in der Zone · 3. Einstieg jetzt · 4. Limit am Bruch setzen (Mischform) · 5. Zone ungültig · 6. Ergebnis TP/SL (an)
Gehandelt wird direkt in TradingView mit dem Pepperstone-Konto.


**Vor dem Bauen testen**
1. Mitte-Strategie auch auf Tages-Zonen
2. Mindest-SL 0,3 × ATR
3. Mischform: Limit am Bruch-Niveau vs. Einstieg auf Kerzenschluss

### Ergebnisse der 3 offenen Tests (Gold, Mitte-Strategie, FVG ≥ 0,5 × ATR, RR 3)

| Test | Trades | TP / SL | Ergebnis | pro Trade | 1. / 2. Hälfte |
|---|---|---|---|---|---|
| Basis H1-Chart, H4-Zone, Tag + Woche, Einstieg Markt | 39 | 19 / 20 | +37 R | 0,95 R | +13 / +24 |
| + Mindest-SL 0,3 × H1-ATR | 39 | 19 / 20 | +37 R | 0,95 R | greift nie (0 verworfen) |
| Limit am Bruch (6 Kerzen gültig) | 33 (6 verpasst) | 15 / 18 | +27 R | 0,82 R | +12 / +15 |
| M15-Chart, H4-Zone, Tag, Markt | 21 | 8 / 13 | +11 R | 0,52 R | – |
| M15 + Mindest-SL 0,3 | 21 | 8 / 13 | +11 R | 0,52 R | greift nie |
| M15, Limit am Bruch | 19 (2 verpasst) | 8 / 11 | +13 R | 0,68 R | – |
| **Tages-Zone**, Mitte-Strategie, Trend Woche | 20 | 7 / 13 | +8 R | 0,40 R | +6 / +2 |
| **Tages-Zone**, Mitte-Strategie, Tag + Woche | 14 | 5 / 9 | +6 R | 0,43 R | +6 / 0 |
| zum Vergleich: Tages-Zone, Limit an der Kante + Swing-SL, Woche | 69 | 42 / 25 | +101 R | 1,46 R | +45 / +56 |

**Entscheidung Tages-Zonen: A** – nur anzeigen und alarmieren (neue Zone, Preis in der Zone, ungültig); Einstiege nur aus H4-Zonen.

→ Mindest-SL wirkt nie (Mitte-Filter hält den SL ohnehin groß genug) · Limit am Bruch: auf H1 schwächer, auf M15 etwas besser – beide Einstiege anbieten · Tages-Zonen: Mitte-Strategie schwach, dort war Limit + Swing-SL deutlich besser.

### Lower-Timeframe-Kombinationen (Gold, Mitte-Strategie, FVG ≥ 0,5 × ATR, Bruch-Fenster 60 Min., RR 3, Tagestrend)

| Einstieg | Daten | Zone M15 | Zone H1 | Zone H2 | Zone H4 |
|---|---|---|---|---|---|
| M1 | 23 Tage | – | 4 Trades, ±0 R | – | – |
| M2 | 44 Tage | – | 5 Trades, −1 R | – | – |
| M5 | 107 Tage | 35 / +2 R (H1-Trend: 30 / +11 R) | 13 / +7 R | 10 / +10 R | 9 / −1 R |
| **M10** | 205 Tage | 53 / +8 R (H1-Trend) | **20 / +20 R (1,0 R/Trade)** | 13 / +15 R (1,15 R/Trade) | 14 / +10 R |
| M15 | 334 Tage | – | **30 / +22 R (0,73 R/Trade)** | 19 / +9 R | 21 / +11 R |

Gegenprobe H1-Zone / Einstieg M10: Silber 26 / +2 R, NAS100 28 / ±0 R → nur Gold.
M1/M2: zu wenig Historie in TradingView – live beobachten.

### H1 + H4-Zonen kombiniert und weitere Märkte (Mitte-Strategie, Tagestrend, Bruch-Fenster 60 Min., RR 3)

| Markt | Chart | Zonen | Daten | Trades | TP / SL | Ergebnis | pro Trade |
|---|---|---|---|---|---|---|---|
| **Gold** | M10 | **H1 + H4** | 205 Tage | 34 | 16 / 18 | **+30 R** | 0,88 R |
| Gold | M10 | H1 + H4, nur ein Trade gleichzeitig | 205 Tage | 33 | 15 / 18 | +27 R | 0,82 R |
| **Gold** | M15 | **H1 + H4** | 334 Tage | 53 | 21 / 32 | **+31 R** | 0,58 R |
| Gold | H1 | H4 (Bruch 5 Kerzen) | 4 Jahre | 55 | 23 / 32 | +37 R | 0,67 R |
| GER40 | M10 | H1 + H4 | 233 Tage | 32 | 13 / 19 | +20 R | 0,63 R |
| GER40 | M15 | H1 + H4 | 366 Tage | 56 | 18 / 38 | +16 R | 0,29 R |
| GER40 | H1 | H4 (Bruch 5 Kerzen) | 4 Jahre | 43 | 11 / 32 | +1 R | ≈ 0 (1. Hälfte +8, 2. Hälfte −7) |
| US500 | M10 | H1 + H4 | 205 Tage | 26 | 6 / 20 | −2 R | ≈ 0 |
| US30 | M10 | H1 + H4 | 205 Tage | 22 | 3 / 19 | −10 R | negativ |
| SPOTCRUDE | M10 | H1 + H4 | 205 Tage | 29 | 8 / 21 | +3 R | ≈ 0 |
| Silber | M10 | H1 | 205 Tage | 26 | 7 / 19 | +2 R | ≈ 0 |
| NAS100 | M10 | H1 | 205 Tage | 28 | 7 / 21 | ±0 R | ≈ 0 |

→ H1 + H4 zusammen addieren sich sauber (kaum Überschneidung) – auf Gold ≈ 1,5 Trades pro Woche bei 0,6–0,9 R/Trade.
→ GER40: im letzten Jahr positiv, über 4 Jahre ±0 – unsicher, nur beobachten. Übrige Märkte ±0 oder negativ.

## Zusammenfassung Plan „Ibo FVG-Zone 1.0“ (ein Indikator für HTF und LTF)

**Auto (Standard) – je nach Chart:**

| Chart | Zone | Trend (Standard) | Bruch-Fenster |
|---|---|---|---|
| M1 – M15 | **H1- und H4-FVG gleichzeitig** | Tag (umschaltbar Tag + Woche) | 60 Minuten |
| H1 (und höher) | **H4-FVG** | **Tag + Woche** (umschaltbar Tag) | 5 Kerzen |
| alle | Tages-FVG | – | nur Anzeige + Alarme, kein Einstieg |

Manuell wählbar: Zone H1 / H2 / H4.

**Märkte:** Gold = getestet und positiv · GER40 = Tabelle „nur beobachten“ (letztes Jahr positiv, über 4 Jahre ±0) · alle anderen = „nicht empfohlen“.

**Mehrere Signale gleichzeitig:** keine Sperre („nur ein Trade gleichzeitig“ kostete im Test 3 R). Der Indikator zeigt jedes Signal; läuft schon ein Trade, steht in der Tabelle der Hinweis „Trade läuft bereits“, damit das doppelte Risiko bewusst ist.

**Regeln:** FVG ≥ 0,5 × ATR der Zone in Trendrichtung · Zone gültig 12 Zonen-Kerzen · Preis läuft in die FVG · Mitte (50 %) berührt → Zone ungültig · Bruch: Schluss über Hoch / unter Tief des Bruch-Fensters · Einstieg Mischform: sofort auf Kerzenschluss **oder** Limit am Bruch-Niveau · SL hinter dem Extrem seit Berührung (+ 0,1 × ATR), Mindest-SL als interne Sicherung · TP RR 3 (einstellbar) · ein Trade pro Zone.

**Anzeige:** dünne Linien (keine Füllung) grün Long / rot Short · Tageszone dicker/kräftiger · Mitte dünn gestrichelt · Zonen gegen den Trend grau und dünn · ungültige Zone grau · Einstieg mit Dreieck, Entry/SL/TP-Linien und Preisschildern · Ergebnis-Label · Tabelle (Status, Trend T/W, aktive Zone, Trefferquote/R, Hinweis „nicht getestet“ außer Gold) · letzte ca. 20 Zonen.

**Alarme** (einzeln schaltbar, H1-/H4- und Tages-Zonen): neue Zone · Preis in der Zone · Einstieg jetzt · Limit am Bruch setzen · Zone ungültig · Ergebnis TP/SL.

### Test Mitte-Regel: Docht vs. Schlusskurs der Zonen-Kerze (Gold, RR 3, vor Kosten)

Variante „Schluss Zone“: Zone erst ungültig, wenn eine Kerze des Zonen-Zeitrahmens (H1/H4) jenseits der Mitte schließt; Einstieg auch während die Zonen-Kerze noch läuft.

| Chart | Mitte-Regel | SL | Trades | TP / SL | Ergebnis | pro Trade | Ø SL (× ATR Chart) |
|---|---|---|---|---|---|---|---|
| M10 (H1 + H4, Tag, 205 Tage) | **Docht (1.0)** | Extrem | 34 | 16 / 18 | **+30 R** | **0,88 R** | 2,3 |
| M10 | Schluss Zone | Extrem | 51 | 21 / 29 | +34 R | 0,67 R | 2,4 |
| M10 | Schluss Zone | andere Kante | 51 | 19 / 31 | +26 R | 0,51 R | 4,4 |
| H1 (H4, Tag + Woche, 4 Jahre) | **Docht (1.0)** | Extrem | 39 | 19 / 20 | **+37 R** | **0,95 R** | 2,4 |
| H1 | Schluss Zone | Extrem | 65 | 26 / 39 | +39 R | 0,60 R | 2,6 |
| H1 | Schluss Zone | andere Kante | 65 | 26 / 39 | +39 R | 0,60 R | 3,7 |

→ Schluss-Regel: 50–65 % mehr Trades, aber fast gleiches Gesamtergebnis – die zusätzlichen Trades sind ≈ ±0 (M10: +17 Trades / +4 R, H1: +26 Trades / +2 R). Nach Kosten eher leicht negativ. SL hinter der anderen Kante: größerer SL, nicht besser.

### Test Gegen-Trend-Einstiege (graue Zonen, Mitte-Strategie, Gold, RR 3, vor Kosten)

| Chart | Zonen / Trend | Daten | Trades | TP / SL | Trefferquote | Ergebnis | pro Trade | Long / Short |
|---|---|---|---|---|---|---|---|---|
| M10 | H1 + H4, Tag – **mit Trend (1.0)** | 205 Tage | 34 | 16 / 18 | 47 % | +30 R | 0,88 R | +10 / +20 |
| M10 | H1 + H4, Tag – nicht mit Trend | 205 Tage | 39 | 12 / 27 | 31 % | +9 R | 0,23 R | 0 / +9 |
| M15 | H1 + H4, Tag – nicht mit Trend | 334 Tage | 61 | 14 / 47 | 23 % | −5 R | −0,08 R | −24 / +19 |
| H1 | H4, Tag + Woche – **mit Trend (1.0)** | 4 Jahre | 39 | 19 / 20 | 49 % | +37 R | 0,95 R | +31 / +6 |
| H1 | H4 – nicht mit Trend (gegen oder neutral) | 4 Jahre | 59 | 17 / 42 | 29 % | +9 R | 0,15 R | +2 / +7 |
| H1 | H4 – klar gegen Trend (Tag und Woche dagegen) | 4 Jahre | 26 | 8 / 18 | 31 % | +6 R | 0,23 R | +2 / +4 |

→ Gegen-Trend-Einstiege: Trefferquote 23–31 % statt 47–49 %, pro Trade 0,15–0,23 R oder negativ – nach Kosten ≈ ±0. Höchstens als graue Info ohne Alarm.

## Für später

- **Vielleicht einbauen:** Einstellung „Mitte-Regel: Docht (Standard) / Schlusskurs Zone“ (Zone erst ungültig, wenn die H1-/H4-Kerze jenseits der Mitte schließt; Einstieg auch während die Zonen-Kerze läuft; SL hinter dem Extrem). Test: mehr Trades, aber fast gleiches Ergebnis – siehe „Test Mitte-Regel“ oben.
- **Vielleicht einbauen:** Einstellung „Gegen-Trend-Einstiege: aus (Standard) / grau anzeigen“ – graue Pfeile/Linien, ⚠ im Label, keine Alarme, eigene Statistik-Zeile. Test: deutlich schwächer (siehe „Test Gegen-Trend-Einstiege“).
