# Für später – offene Ideen

Alles, was wir uns vorgemerkt haben, an einer Stelle. Erledigtes ist durchgestrichen.

## Ibo FVG-Zone (`fvg-zone/`)
- **Vielleicht einbauen:** Einstellung „Mitte-Regel: Docht (Standard) / Schlusskurs Zone“ (Zone erst ungültig, wenn die H1-/H4-Kerze jenseits der Mitte schließt; Einstieg auch während die Zonen-Kerze läuft; SL hinter dem Extrem). Test: mehr Trades, aber fast gleiches Ergebnis – siehe „Test Mitte-Regel“ in [`fvg-zone/tests.md`](fvg-zone/tests.md).
- **Vielleicht einbauen:** Einstellung „Gegen-Trend-Einstiege: aus (Standard) / grau anzeigen“ – graue Pfeile/Linien, ⚠ im Label, keine Alarme, eigene Statistik-Zeile. Test: deutlich schwächer (siehe „Test Gegen-Trend-Einstiege“ in [`fvg-zone/tests.md`](fvg-zone/tests.md)).

## Ibo IFVG-CISD HTF (`ifvg-cisd-htf/`)
- **Für 1.1 vorgemerkt:** H1-Profil FVG-Mindestgröße 0,15 statt 0,3 × ATR (automatisch bei Profil Auto auf H1; H2 und H4 bleiben 0,3, keine neue Einstellung). Test Gold (ganzer Zeitraum, ohne Hälften-Split):

  | Chart | FVG-Mindestgröße | Signale | Ergebnis | pro Signal |
  |---|---|---|---|---|
  | H1 | 0,3 | 280 | +91 R | 0,33 R |
  | H1 | 0,2 | 381 | +115 R | 0,30 R |
  | H1 | 0,15 | 449 | +137 R | 0,30 R |
  | H2 | 0,15 | 406 | +90 R | 0,22 R |
  | H4 | 0,15 | 426 | +62 R | 0,15 R |

  Bis dahin zum Ausprobieren: Profil „manuell“ + Mindestgröße FVG 0,15 (entspricht dem H1-Profil).
- **Fairer Vergleich H1 / H2 / H4:** alle drei über denselben Zeitraum (z. B. 2023 bis heute) rechnen, grob mit Kosten (Spread/Kommission). Frage: Ist H1 wirklich besser oder profitiert es nur von der starken Gold-Phase 2025/26?
- **Idee: HTF-Signal sehen, auf kleiner Zeiteinheit einsteigen.** Signal/IFVG auf H1, H2 oder H4 erkennen (große Umkehrbewegung), den Einstieg aber auf M2, M5, M10 oder M15 nehmen → SL viel enger, TP (HTF-Ziel) bleibt → viel größeres RR. Umsetzung z. B.: HTF-IFVG-Zone + HTF-Ziel auf dem kleinen Chart anzeigen und LTF-Signale (wie 1.4.2) in Richtung der HTF-Umkehr innerhalb der Zone hervorheben. Vorher testen: Wie oft wird der enge SL ausgestoppt, bevor die große Bewegung startet? (Trefferquote sinkt, RR steigt – was bleibt unterm Strich?)
- HTF-IFVG auch auf dem M5-Chart anzeigen (wo liegt die H1-/H4-Umkehrzone?) – Teil der Idee oben.
- M15 als eigenes Profil testen (mit Killzone-★), nur wenn der Test gut ist. **Teilergebnis 03.12.2026:** HTF 1.0 auf M15 mit FVG 0,2 × ATR statt 0,3 → 421 Signale mit Trend, +137 R (+0,33 R/Signal) statt +23,7 R; Details in `ifvg-cisd-htf/tests.md`. Als Profil „M15“ in HTF 1.1 aufnehmen (zusammen mit Issue #14).
- Silber und Indizes testen.

## Sessions-Indikator (`sessions-indikator/`) – ~~Version 1.1~~ → gebaut 08.12.2026, Datei [`sessions-indikator/archiv/tjr-style-sessions-1.1.pine`](sessions-indikator/archiv/tjr-style-sessions-1.1.pine)

Gesammelt und gebaut 08.12.2026 (Ibo), heute aktuell: 1.2. Basis: [`sessions-indikator/archiv/tjr-style-sessions-1.0.pine`](sessions-indikator/archiv/tjr-style-sessions-1.0.pine).

| Nr. | Änderung | Stand |
|---|---|---|
| 1 | **Day Open** (wie „Open Lines“ von Nephew Sam, eigener Code): waagerechte Linie auf der Eröffnung der Kerze um **00:00 Wiener Zeit** (wie Ibos Nephew-Sam-Einstellung GMT+1 / 0:00; mit Zeitzone Europe/Vienna stimmt es auch in der Sommerzeit), grün, Beschriftung „Day Open“ am rechten Ende. Einstellungen: ein/aus, Uhrzeit, **„Max. Linien“ (Standard 10)**, **„Linie verlängern (Stunden)“ (Standard 24)**, **„Linienstärke“ 1–4 (Standard 2 = so dick wie die Session-Linien)**, **„Schriftgröße“ winzig / klein / normal** (Standard winzig). | gebaut (1.1) |
| 2 | **Session-Linien:** ein Regler für alle drei Sessions reicht – bleibt wie in 1.0 („Line Width“). | entschieden (08.12.2026), keine Änderung |

### ~~Sessions-Indikator 1.2~~ → gebaut 08.12.2026, Datei [`sessions-indikator/archiv/tjr-style-sessions-1.2.pine`](sessions-indikator/archiv/tjr-style-sessions-1.2.pine)

| Nr. | Änderung | Stand |
|---|---|---|
| 1 | ~~Session-Linien verlängerbar~~ – schon vorhanden („Extend Asia / London / NY (mins)“), bleibt wie es ist (Ibo, 08.12.2026). | erledigt, keine Änderung |
| 2 | **Daily Time Lines einbauen** (aus Ibos Indikator „Ibrahim - Daily Time Lines“, Original in [`sessions-indikator/archiv/ibrahim-daily-time-lines.pine`](sessions-indikator/archiv/ibrahim-daily-time-lines.pine)): senkrechte Linien über den ganzen Chart zu 5 Uhrzeiten, nur für heute. Werte wie im Original: 08:00 blau, 11:00 rot, 14:30 orange, 17:00 rot, 19:30 orange, Transparenz 80, Linienstärke 4 (1–5), Uhrzeiten und Farben einstellbar. Eigene Gruppe „Zeitlinien“ mit Schalter ein/aus, Zeitzone = „Session Timezone“ des Sessions-Indikators (Ibo: passt). Entschieden 08.12.2026: **nur heute** (wie Original), **keine Beschriftung**. | gebaut (1.2) |

## Ibo IFVG-CISD (`ifvg-cisd/`)

### ~~Version 1.6~~ → gebaut 07.12.2026 (Basis 1.4.2), Datei [`ifvg-cisd/archiv/ibo-ifvg-cisd-1.6.pine`](ifvg-cisd/archiv/ibo-ifvg-cisd-1.6.pine), Details in [`ifvg-cisd/versionen.md`](ifvg-cisd/versionen.md)

| Nr. | Idee | Entscheidung |
|---|---|---|
| 1 | **Trendstreifen am unteren Rand** (grün = aufwärts, rot = abwärts, neutral = leer), zeigt den Trend des eingestellten Trend-Filters, ein- und ausschaltbar (Schalter „Trendstreifen anzeigen“, **Standard an**) | angenommen |
| 2 | **H2 im Trend-Filter** (Auswahl: Aus, M5, M15, H1, **H2**, H4; Standard bleibt H1) und H2-Pfeil in der Trend-Zeile der Tabelle (eine Zeile: `M5 ▲ M15 ▼ H1 ▲ H2 ▲ H4 ▲ → nur Long`) | angenommen |
| 3 | **Statistik in der Tabelle oben** wie bei FVG-Zone: zählt die Alarm-Signale (folgt „Alarme ab Note“ und „Alarme nur in Killzones“; bei Ibos Einstellung – Note C, ohne Killzone-Haken – also alle Signale mit Trend), vor Kosten, getrennt für aggressiv und Limit (Anzahl · Trefferquote · R). Limit zählt nur, wenn gefüllt; Kerze mit SL und TP zählt als SL. Beispiel: `Aggressiv 296 · 43 % · +99 R \| Limit 241 · 34 % · +87 R` | angenommen (07.12.2026: Zählweise festgelegt) |
| 4 | **Tabelle ein- und ausschaltbar** (ganze Tabelle) | angenommen |
| 5 | **Long / Short getrennt**: eine Zeile mit der Summe je Richtung (`Long 109 · −35 R \| Short 191 · +221 R`) und **zuschaltbar** die Aufteilung nach aggressiv und Limit (zwei Zeilen: `Long  Aggr … \| Limit …` / `Short Aggr … \| Limit …`). Schalter „Long/Short nach Einstieg aufteilen“, Standard aus, damit die Tabelle klein bleibt | angenommen (07.12.2026: Aufteilung zuschaltbar) |
| 6 | **Sweep sichtbar machen** (bisher gibt der Sweep nur einen ★, es gibt keine Markierung im Chart): **A** im Label steht, welche Bestätigungen den Stern gegeben haben (z. B. „B ★★ · Sweep · Disp“) und **B** der abgeholte Level als dünne gepunktete Linie mit „SSL“ (Long) bzw. „BSL“ (Short) an der Sweep-Kerze, nur bei Signalen mit Sweep. Ein- und ausschaltbar („Sweep markieren“, Standard an). Der alte Schalter „Sweep verlangen“ wird zu „Nur Signale mit Sweep“ umbenannt. Hinweis: Auf M2 gibt der Sweep keinen ★ (Test: dort schwächer), die Markierung soll trotzdem erscheinen. | angenommen (A + B) |
| 7 | **CISD sichtbar machen** (bisher keine Markierung: CISD ist nur eine zweite Schluss-Bedingung in der Signal-Kerze): **schwarze, durchgehende** Linie mit der Beschriftung „CISD“ (kleine schwarze Schrift ohne Kasten, **rechts neben dem Linienende** auf der Signal-Kerze, nicht darüber) auf Höhe der Eröffnung der mittleren FVG-Kerze, ab der FVG bis zur Signal-Kerze (so unterscheidet sie sich von der gepunkteten Sweep-Linie). Schalter „CISD markieren“. Testfall: Gold M5 27.11., 02:00 | **vorgemerkt** (03.12.2026, Ibo) |
| – | Longs auf M5 optional grau und ohne Alarm | **nicht gemacht** – die Longs waren im Test nur im Abwärtstrend schwach; im Aufwärtstrend sollten sie funktionieren. Erst prüfen, wenn Gold wieder steigt. |

Die Netto-Auswertung (Spread, Kommission, Drawdown) bleibt im Statistik-Werkzeug 1.5. Testzahlen dazu: [`ifvg-cisd/versionen.md`](ifvg-cisd/versionen.md), Abschnitt „Tests zur Planung von 1.6“.

**Zu prüfen, sobald es einen Aufwärtstrend gibt:** Funktionieren die M5-Long-Signale dann so gut wie jetzt die Short-Signale? (Aktuell: Long −38 R, Short +232 R in einer Gold-Abwärtsphase.)

### ~~Version 1.6.1~~ → gebaut 13.12.2026 (Basis 1.6), Datei [`ifvg-cisd/ibo-ifvg-cisd-1.6.1.pine`](ifvg-cisd/ibo-ifvg-cisd-1.6.1.pine), Details in [`ifvg-cisd/versionen.md`](ifvg-cisd/versionen.md) und Issue #25

| Nr. | Änderung | Stand |
|---|---|---|
| 1 | **CISD-Schrift wächst mit der Linie:** „CISD-Linie Stärke“ 1–3 steuert Linie und Schrift (1 = winzig, 2 = klein, 3 = normal). | gebaut |
| 2 | **FVG-Bestätigung** auf M5 und M2: neue FVG in Signalrichtung auf der Signal-Kerze oder den 2 Kerzen danach (mit oder ohne Überlappung), ersetzt BPR. | gebaut |
| 3 | ~~RSI-Stern~~ – im Test innerhalb M15-FVG ohne Nutzen. | gestrichen (13.12.2026) |
| 4 | **M15-FVG-Regel fest** (M5 und M2): Signal zählt nur, wenn das 20-Kerzen-Extrem eine offene M15-FVG in Signalrichtung erreicht hat (überrannt zählt). Sonst grau ohne Alarm. Auslösende Zone zuschaltbar (Standard aus). | gebaut |
| 5 | **CISD-Toleranz 0,2 × ATR** fest, nur M5-Profil. | gebaut |
| 6 | **Stufen statt Sterne:** A+ (2–3 Bestätigungen), A (1), B (0). M5: Killzone, FVG, Displacement. M2: Disc/Prem, Displacement, FVG. Sweep nur noch als Linie. Alarme Standard ab A. | gebaut |

### Weitere Ideen
1. Stufe 2 (ICT): **SMT-Divergenz** (NAS100/US500/US30, Gold/Silber)
2. Stufe 2 (ICT): **HTF-Bias / Draw on Liquidity** (HTF-Indikator)
3. ~~Stufe 2 (ICT): **Liquiditäts-Levels** als Sweep-Ziele (Asia-Range, Vortag, Midnight Open)~~ → getestet 03.12.2026, verworfen (Level-Sweep zu selten, Ziel an Levels schlechter), siehe [`ifvg-cisd/versionen.md`](ifvg-cisd/versionen.md), Abschnitt „ICT-Ideen getestet“
4. ~~Lot-Rechner~~ → erledigt in 1.4.2
5. IFVG-CISD auf **M1** abstimmen (aktuell negativ)
6. IFVG-CISD in den **LTF-Indikator** einbauen, wenn bewährt
7. ~~**News-Filter**~~ → nicht nötig, Ibo prüft News-Zeiten im Wirtschaftskalender (13.12.2026)
8. ~~Strategie-Version~~ → erledigt in 1.5
9. ~~ICT-Killzones farbig~~ → erledigt in 1.4.2 (Asia rot, London hellblau, NY AM orange, NY PM dunkelblau)
10. ~~Drawdown-Zähler~~ → erledigt in 1.5: im IFVG-CISD: größter Rückgang zwischendurch (in R) und längste Verlustserie (Anzahl Trades) im Datenfenster
11. ~~Spread/Kommission~~ → erledigt in 1.5: in der Auswertung berücksichtigen (z. B. Abzug in R pro Trade), damit die Ergebnisse realistischer sind
- **M10 / M15 für 1.4.2 (Test 01.12.2026, Gold, Standard-Einstellung Trend H1, beide Einstiege, brutto, nur Signale mit Trend):** M10 (≈ 205 Tage) 296 Signale, +39 R (0,13 R/Signal; gegen den Trend sogar +69 R → H1-Filter passt dort nicht) · M15 (≈ 334 Tage) 284 Signale, −56 R · zum Vergleich M5 (≈ 107 Tage) 304 Signale, +185 R. Auto nimmt auf M10/M15 das M5-Profil (nie dafür abgestimmt). Später: eigene Profile für M10/M15 testen und alle Zeitrahmen über denselben Zeitraum vergleichen. Wichtig für die Idee „HTF-Signal, Einstieg auf kleiner Zeiteinheit“ (siehe `ifvg-cisd-htf/`): bisher eignen sich M2 und M5 am besten.
