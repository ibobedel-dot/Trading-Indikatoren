# Ibo IFVG-CISD

ICT-Modell **Inversion Fair Value Gap + CISD** (Umkehrsignal) für **M2 und M5** auf Gold (Pine Script v6).
**Status: in Nutzung** · aktuelle Version **1.6**

| Datei | Wofür |
|---|---|
| [`ibo-ifvg-cisd-1.6.pine`](ibo-ifvg-cisd-1.6.pine) | **Der Indikator** (in TradingView „Ibo IFVG-CISD 1.6“) |
| [`ibo-ifvg-cisd-1.5.pine`](ibo-ifvg-cisd-1.5.pine) | Statistik / Prüfwerkzeug (gleiche Signale, netto nach Kosten) |
| [`ibo-ifvg-cisd-1.5-strategie.pine`](ibo-ifvg-cisd-1.5-strategie.pine) | Strategietester (gleiche Signale als Orders) |
| [`trade-journal-vorlage.csv`](trade-journal-vorlage.csv) | Vorlage für deine Trade-Notizen (Excel, Semikolon) |
| [`archiv/`](archiv/) | ältere Versionen 1.0 – 1.4.2 und 1.4.3 (Alternative mit HTF-Zone, nicht genutzt) |
| [`versionen.md`](versionen.md) | alle Änderungen und Tests je Version |

## So funktioniert es (Long, Short spiegelverkehrt)
1. Eine bärische FVG wird gemerkt (ab Mindestgröße).
2. **Signal:** Eine Kerze schließt über der FVG-Oberkante und über der Eröffnung ihrer mittleren Kerze (CISD), innerhalb von 10 Kerzen. Das ist der **aggressive Einstieg** (eigener Alarm).
3. **Plan:** Limit an der IFVG beim Rücklauf (gilt 2 Stunden), mit Alarmen „Plan“ · „nahe“ · „gefüllt / ungültig“.
4. **SL** unter dem Tief der Bewegung, **TP** am nächsten Swing (Mindest-RR).
5. **★ Bestätigungen** (keine Hürden): Sweep, Killzone, Premium/Discount, Displacement, BPR → Note A / B / C.
6. **Trend-Filter** (Standard H1): Signale gegen den Trend sind grau und lösen keinen Alarm aus.

Profil „Auto“: M1–M3 → M2-Profil, sonst M5-Profil. Trend-Filter M5, M15, H1, H2 oder H4. Dazu: lila Rahmen um die IFVG (Linienart/Stärke einstellbar), Lot-Rechner in der Tabelle, farbige Killzones (zuschaltbar).

**Neu in 1.6 (Anzeige, Signale unverändert):** Trendstreifen am unteren Rand · Statistik und Long/Short in der Tabelle (nur Alarm-Signale, vor Kosten; Aufteilung nach Einstieg zuschaltbar) · Tabelle ein-/ausschaltbar · Label nennt die ★-Gründe (z. B. „B ★★ · Sweep · Disp“) · gepunktete SSL-/BSL-Linie am abgeholten Level · schwarze CISD-Linie auf der Eröffnung der mittleren FVG-Kerze.

## Ergebnisse (Gold, vor Kosten, nur Signale mit Trend)
- **M5** (≈ 106 Tage): +178 R · **M2** (≈ 43 Tage): +113 R – das war eine Abwärtsphase von Gold.
- Über längere Zeit schwächer: M5 Dez 2025 – Aug 2026 netto Profit-Faktor 0,78 (siehe `versionen.md`, Abschnitt 1.5).
- **Longs sind auf M5 schwach**, kein Filter repariert das.
- **Nur Gold** ist profitabel, alle anderen Märkte sind schon brutto negativ.
- **M10 / M15** passen nicht (M10 +39 R, M15 −56 R); eigene Profile dafür sind offen.

Weitere Ideen: siehe [`../fuer-spaeter.md`](../fuer-spaeter.md).
