# Ibo IFVG-CISD HTF

Gleiches Umkehrsignal wie **Ibo IFVG-CISD 1.4.2** (Inversion Fair Value Gap + CISD), angepasst für die höheren Zeitrahmen **H1, H2 und H4** (Pine Script v6).

| Datei | Status |
|---|---|
| `ibo-ifvg-cisd-htf-1.0.pine` | **aktuell** |

## Ibo IFVG-CISD HTF 1.0

Datei: `ibo-ifvg-cisd-htf-1.0.pine` · Basis 1.4.2 · Charts H1, H2, H4 · 24 Einstellungen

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

### Tests (Gold, PEPPERSTONE:XAUUSD, beide Einstiege, brutto, nur Signale mit Trend)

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

## Für später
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
- M15 als eigenes Profil testen (mit Killzone-★), nur wenn der Test gut ist.
- Silber und Indizes testen.

## Versionen

| Version | Änderung |
|---|---|
| 1.0 | Erste Version: Signal wie 1.4.2, Profile H1/H2/H4, Trend-Filter H2/H4/Tag/Woche (Auto), Struktur BOS/CHoCH schaltbar, Limit nach Kerzen, Wochenend-Lücke, Laufzeit 2 Wochen, Rahmen gepunktet, ohne Killzones und Lot-Rechner. |

## In TradingView verwenden

Den Inhalt der `.pine`-Datei kopieren, im Pine-Editor einfügen und auf **Zum Chart hinzufügen** klicken. In TradingView heißt das Skript „Ibo IFVG-CISD HTF 1.0“.
