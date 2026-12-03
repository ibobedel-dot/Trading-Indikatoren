# Ibo IFVG-CISD HTF – Tests

[← zurück zur Übersicht](README.md)

## Tests (Gold, PEPPERSTONE:XAUUSD, beide Einstiege, brutto, nur Signale mit Trend)

Werte wurden auf der ersten Hälfte gesucht und auf der zweiten geprüft. Nur Werte, die in beiden Hälften nicht schlechter sind, wurden übernommen.

**Trend-Filter je Chart**

| Chart (Daten) | Filter | Signale | Ergebnis | 1. Hälfte | 2. Hälfte |
|---|---|---|---|---|---|
| H1 (≈ 3,9 Jahre) | H4 | 257 | +6,0 R | −36,8 | +42,8 |
| H1 | **Tag** | 280 | **+91,2 R** | −20,2 | +111,3 |
| H1 | Woche | 285 | +91,9 R | −18,3 | +110,2 |
| H2 (≈ 6,9 Jahre) | **Tag** | 256 | **+87,2 R** | +12,1 | +75,0 |
| H2 | Woche | 253 | +50,8 R | −45,7 | +96,4 |
| H4 (≈ 14 Jahre) | Tag | 271 | +22,4 R | −9,6 | +31,9 |
| H4 | **Woche** | 267 | **+91,9 R** | +2,5 | +89,4 |

Hälften: H1 geteilt am 15.12.2024, H2 am 01.01.2024, H4 am 01.09.2019.

**Weitere Werte (H1 mit Tag, H4 mit Woche)**

| Test | Ergebnis | Entscheidung |
|---|---|---|
| H1 Limit 6 / 12 / 24 Kerzen | +84,0 / +91,2 / +92,0 R | 12 |
| H1 Mindest-RR 1,5 / 2,0 / 2,5 | +91,2 / +72,8 / +93,7 R | 1,5 (kein klarer Trend) |
| H4 Limit 6 / 12 Kerzen | +91,9 / +82,3 R | 6 |
| H4 Wochen-Pivot 5 / 3 | +91,9 / +97,6 R (1. Hälfte +2,5 / −5,5) | 5 |

**Long / Short (Standard-Einstellung)**

| Chart | Long | Short |
|---|---|---|
| H1 (Tag) | 173 Signale, +25,8 R | 107 Signale, +65,4 R |
| H2 (Tag) | 121 Signale, +91,0 R | 135 Signale, −3,8 R |
| H4 (Woche) | 138 Signale, +64,8 R | 129 Signale, +27,1 R |

**Einordnung**
- Pro Signal ≈ +0,3 R brutto (beide Einstiege zusammen). Spread und Kommission sind nicht abgezogen.
- Auf allen drei Zeitrahmen ist die **erste Hälfte schwach** (H1 sogar leicht negativ), der Gewinn kommt vor allem aus der zweiten Hälfte (starke Gold-Bewegung 2025/2026). Also kein Selbstläufer – der Blick auf den höheren Zeitrahmen bleibt wichtig.
- Ein Trend-Filter, der nur eine Stufe höher liegt (H1 → H4), hilft kaum. Der Tag bzw. die Woche wirkt deutlich besser.
- Getestet nur auf Gold. Andere Märkte noch nicht.

## HTF 1.0 auf M15 (Test 03.12.2026)

Gold M15, ca. 336 Tage, nur Signale mit Trend (Filter Auto), beide Einstiege, vor Kosten. HTF 1.0 läuft auf M15 (Auto nimmt das H1-Profil). Zum Vergleich: LTF 1.4.2 auf M15 −56 R bei 284 Signalen.

**Trend-Filter (Standard-Profil)**

| Trend-Filter | Signale mit Trend | Ergebnis | Long | Short |
|---|---|---|---|---|
| Auto | 303 | +23,7 R | −38,9 R (100) | +62,6 R (203) |
| Woche | 285 | +29,9 R | −26,5 R (155) | +56,4 R (130) |
| H4 | 320 | +9,2 R | −81,5 R (140) | +90,7 R (180) |

**Limit-Dauer (Profil manuell, FVG 0,3):** 12 Kerzen +23,7 R · 24 Kerzen +30,0 R · 48 Kerzen +19,9 R → Rauschen, 12 bleibt.

**Mindestgröße FVG (Profil manuell, Trend Auto)**

| FVG (× ATR) | Signale mit Trend | Ergebnis | pro Signal | Long | Short |
|---|---|---|---|---|---|
| 0,5 | 139 | +39,5 R | +0,28 | −13,8 R (35) | +53,3 R (104) |
| 0,3 (Standard) | 303 | +23,7 R | +0,08 | −38,9 R (100) | +62,6 R (203) |
| 0,2 | 421 | +137,0 R | +0,33 | −10,9 R (141) | +147,8 R (280) |
| 0,15 | 498 | +142,0 R | +0,29 | −17,9 R (168) | +159,9 R (330) |
| 0,1 | 594 | +192,6 R | +0,32 | −17,7 R (196) | +210,3 R (398) |

**Einordnung**
- Auf M15 entscheidet die FVG-Größe, nicht Limit-Dauer oder Trend-Filter. Kleiner als 0,3 ist deutlich besser (≈ +0,3 R pro Signal statt +0,08 R). Passt zu Issue #14 (HTF 1.1, FVG 0,15 im H1-Profil).
- Empfehlung für M15 ohne Programmänderung: Profil „manuell", FVG 0,2.
- Note C verliert (bei 0,2: −77 R), Note A +99 R → Alarme ab Note B könnten sich lohnen.
- Short trägt fast alles, Long ist überall negativ (Gold-Abwärtsphase). Der Standard 0,3 wirkt als Ausreißer. Vor Kosten, eine Marktphase, nur Gold.
