# Ibo IFVG-CISD

ICT-Modell **Inversion Fair Value Gap + CISD** (Umkehrsignal) für **M2 und M5** auf Gold (Pine Script v6).
**Status:** 1.6 in Nutzung, **1.7.3 in Test** · aktuelle Version **1.7.3**

| Datei | Wofür |
|---|---|
| [`ibo-ifvg-cisd-1.7.3.pine`](ibo-ifvg-cisd-1.7.3.pine) | **Der Indikator** (in TradingView „Ibo IFVG-CISD 1.7.3“) |
| [`ibo-ifvg-cisd-1.5.pine`](ibo-ifvg-cisd-1.5.pine) | Statistik / Prüfwerkzeug (gleiche Signale, netto nach Kosten) |
| [`ibo-ifvg-cisd-1.5-strategie.pine`](ibo-ifvg-cisd-1.5-strategie.pine) | Strategietester (gleiche Signale als Orders) |
| [`trade-journal-vorlage.csv`](trade-journal-vorlage.csv) | Vorlage für deine Trade-Notizen (Excel, Semikolon) |
| [`archiv/`](archiv/) | ältere Versionen 1.0 – 1.7.2 und 1.4.3 (Alternative mit HTF-Zone, nicht genutzt) |
| [`versionen.md`](versionen.md) | alle Änderungen und Tests je Version |

## So funktioniert es (Long, Short spiegelverkehrt)
1. Eine bärische FVG wird gemerkt (ab Mindestgröße).
2. **Signal:** Eine Kerze schließt über der FVG-Oberkante und über der Eröffnung ihrer mittleren Kerze (CISD; auf M5 mit 0,2 × ATR Toleranz), innerhalb von 10 Kerzen. Das ist der **aggressive Einstieg**.
3. **Plan (empfohlen):** Limit an der IFVG beim Rücklauf (gilt 2 Stunden). Ein Alarm je Signal mit Limit-Plan und aggressivem Einstieg, danach „gefüllt“ oder „ungültig“. Im TradingView-Alarm „Any alert() function call“ wählen. Im Test ist das Limit besser als der aggressive Einstieg.
4. **SL** unter dem Tief der Bewegung, **TP** am nächsten Swing (Mindest-RR) oder fest RR 2,0 / 2,5 / 3,0.
5. **Setup-Stufe:** A+ (2–3 Bestätigungen), A (1), B (0). M5: Killzone, neue FVG, Displacement. M2: Disc/Prem, Displacement, neue FVG. Alarme Standard ab A.
6. **Trend-Filter** (Standard H1) **und M15-FVG:** Ein Signal braucht den Trend und eine offene M15-FVG in Signalrichtung, die das Extrem der Bewegung erreicht hat. Auf M2 muss die M15-FVG frisch sein (erste Berührung in den letzten 20 Kerzen), Stufe B ist auf M2 ausgeblendet. Sonst grau ohne Alarm.
7. **Handelszeiten** (zuschaltbar): zwei Fenster in deutscher Zeit, außerhalb grau ohne Alarm.

Profil „Auto“: M1–M3 → M2-Profil, sonst M5-Profil. Trend-Filter M5, M15, H1, H2 oder H4. Dazu: lila Rahmen um die IFVG (Linienart/Stärke einstellbar), Rahmen und CISD-Linie verlängerbar, Lot-Rechner in der Tabelle, Statistik-Zeilen zuschaltbar.

**Neu in 1.7.3 (nur Anzeige):** Schalter „Graue Signale“ (Gruppe Trend-Filter, ersetzt „Gegen-Trend-Signale“): „anzeigen“ (Standard) oder „ausblenden“. Gilt für alle grauen Signale, egal aus welchem Grund (gegen den Trend, nicht in M15-FVG, gegen USDX, außerhalb der Handelszeit, Ablehnungs-Kerze). Ausgeblendet erscheinen kein Label, kein Dreieck, kein Rahmen, keine Linien und keine Preisschilder. Graue Signale bleiben auch nach dem Abschluss grau, das Ergebnis steht als ✓/✗ im Text. Grün/Rot gibt es nur noch für blaue Signale. Blaue Signale, Alarme und R sind gleich wie in 1.7.2.

**Neu in 1.7.2 (USDX-Bestätigung, nur für Gold gedacht):** Schalter „USDX-Bestätigung (H4)“ in der Gruppe Trend-Filter, Standard an: Ein Gold-Signal zählt nur, wenn der H4-Trend von PEPPERSTONE:USDX in die Gegenrichtung zeigt (Gold Long → USDX abwärts), sonst grau ohne Alarm („gegen USDX“). Dazu „M5: mit USDX-Bestätigung Alarm schon ab B“ (Gruppe Alarme, Standard an, nur wenn „Alarme ab Stufe“ = A) und der Hinweis „USDX ✓“ im Label, wenn der USDX in den letzten 3 Kerzen eine große Kerze gegen das Gold-Signal hatte (nur Anzeige). Die Tabelle zeigt den USDX-H4-Trend. Test netto Gold M5: 94 Alarm-Signale +136 R statt 109 Signale +108 R (siehe `versionen.md`).

**Neu in 1.7.1:** Schalter „Einstiegs-FVG ohne Ablehnung“ (Gruppe Setup, Standard aus): ist die 3. Kerze der FVG, die invertiert wird, eine Gegenkerze mit Schluss im Körper der 2. Kerze, wird das Signal grau ohne Alarm. Das Label zeigt immer die Art der 3. Kerze (Kons / Exp / Abl). Im Test gleich viel R mit etwa einem Viertel weniger Alarmen (siehe `versionen.md`).

**Neu in 1.7:** Handelszeiten · TP wählbar · M2 nur frische M15-FVG, Stufe B auf M2 aus · ein Plan-Alarm statt vieler · Rahmen/CISD-Linie verlängerbar · Statistik schaltbar · 27 statt 35 Einstellungen.

**Neu in 1.6.1:** M15-FVG-Regel (Zone zuschaltbar) · Stufen A+/A/B statt Sterne · FVG-Bestätigung statt BPR · CISD-Toleranz auf M5 · CISD-Schrift wächst mit der Linie. Ergebnis im Test: etwa ein Drittel der Alarme, gleich viel R (siehe `versionen.md`).

**Neu in 1.6 (Anzeige):** Trendstreifen am unteren Rand · Statistik und Long/Short in der Tabelle (nur Alarm-Signale, vor Kosten; Aufteilung nach Einstieg zuschaltbar) · Tabelle ein-/ausschaltbar · Label nennt die ★-Gründe (z. B. „B ★★ · Sweep · Disp“) · gepunktete SSL-/BSL-Linie am abgeholten Level · schwarze CISD-Linie auf der Eröffnung der mittleren FVG-Kerze.

## Ergebnisse (Gold, vor Kosten, nur Signale mit Trend)
- **M5** (≈ 106 Tage): +178 R · **M2** (≈ 43 Tage): +113 R – das war eine Abwärtsphase von Gold.
- Über längere Zeit schwächer: M5 Dez 2025 – Aug 2026 netto Profit-Faktor 0,78 (siehe `versionen.md`, Abschnitt 1.5).
- **Longs sind auf M5 schwach**, kein Filter repariert das.
- **Nur Gold** ist profitabel, alle anderen Märkte sind schon brutto negativ.
- **M10 / M15** passen nicht (M10 +39 R, M15 −56 R); eigene Profile dafür sind offen.

Weitere Ideen: siehe [`../fuer-spaeter.md`](../fuer-spaeter.md).
