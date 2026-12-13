# Ibo IFVG-CISD HTF

Gleiches Umkehrsignal wie **IFVG-CISD 1.4.2** (Inversion Fair Value Gap + CISD), angepasst für die höheren Zeitrahmen **H1, H2 und H4** (Pine Script v6).
**Status: in Test** (Gold) · aktuelle Version **1.0**

| Datei | Wofür |
|---|---|
| [`ibo-ifvg-cisd-htf-1.0.pine`](ibo-ifvg-cisd-htf-1.0.pine) | **Der Indikator** (in TradingView „Ibo IFVG-CISD HTF 1.0“) |
| [`tests.md`](tests.md) | alle Tests auf Gold (Trend-Filter, Limit-Dauer, RR, Long/Short) |
| [`versionen.md`](versionen.md) | alle Einstellungen und Unterschiede zu 1.4.2 im Detail |

## Was gleich bleibt wie 1.4.2
Signal (IFVG + CISD), aggressiver und konservativer Einstieg, SL/TP, Alarme, Label, Tabelle, Preisschilder.

## Was anders ist
| Punkt | HTF 1.0 |
|---|---|
| Profile | Auto: H1, H2, H4 (oder manuell) |
| Trend-Filter (Auto) | **H1-Chart → Tag · H2-Chart → Tag · H4-Chart → Woche** (Auswahl: H2, H4, Tag, Woche); Pivot 5 |
| **Struktur BOS / CHoCH** | Strukturbrüche des Chart-Zeitrahmens als dünne gestrichelte Linien (grün nach oben, rot nach unten), **an/aus schaltbar** – nur zum Anschauen |
| Limit gültig | nach Kerzen: H1 12 · H2 8 · H4 6 |
| Wochenend-Lücke | FVGs über die Lücke zählen nicht |
| Laufzeit der Trades | höchstens 2 Wochen |
| Lila Rahmen | durchgehend / gestrichelt / **gepunktet** (Standard), Stärke 1–3 |
| Weggelassen | Killzones, Lot-Rechner |

## Ergebnisse (Gold, vor Kosten, Trend-Signale)
| Chart | Zeitraum | Signale | Ergebnis |
|---|---|---|---|
| H1 (Tagestrend) | ≈ 3,9 Jahre | 280 | +91 R |
| H2 (Tagestrend) | ≈ 6,9 Jahre | 256 | +87 R |
| H4 (Wochentrend) | ≈ 14 Jahre | 267 | +92 R |

Pro Signal ≈ +0,3 R. Der Gewinn kommt vor allem aus der starken Gold-Phase 2025/26, die erste Hälfte ist schwach (H1 leicht negativ). Nur auf Gold getestet.

## Versionen
| Version | Änderung |
|---|---|
| 1.0 | Erste Version: Signal wie 1.4.2, Profile H1/H2/H4, Trend-Filter H2/H4/Tag/Woche (Auto), Struktur BOS/CHoCH schaltbar, Limit nach Kerzen, Wochenend-Lücke, Laufzeit 2 Wochen, Rahmen gepunktet, ohne Killzones und Lot-Rechner. |

Offene Ideen (u. a. H1-Profil mit FVG 0,15 × ATR): [`../fuer-spaeter.md`](../fuer-spaeter.md)
