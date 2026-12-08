# Trading – Indikatoren

Eigene TradingView-Indikatoren (Pine Script v6) für Pepperstone-Märkte. Schwerpunkt Gold (XAUUSD).

## Schnellstart: welche Datei kopiere ich?

| Indikator | Datei (zum Kopieren) | Chart | Märkte | Status |
|---|---|---|---|---|
| **Ibo IFVG-CISD** – Umkehr | [`ifvg-cisd/ibo-ifvg-cisd-1.6.pine`](ifvg-cisd/ibo-ifvg-cisd-1.6.pine) | M2, M5 | Gold | **in Nutzung** |
| **Ibo IFVG-CISD HTF** – Umkehr, höhere Zeitrahmen | [`ifvg-cisd-htf/ibo-ifvg-cisd-htf-1.0.pine`](ifvg-cisd-htf/ibo-ifvg-cisd-htf-1.0.pine) | H1, H2, H4 | Gold | in Test |
| **Ibo FVG-Zone** – Fortsetzung im Trend | [`fvg-zone/ibo-fvg-zone-1.0.pine`](fvg-zone/ibo-fvg-zone-1.0.pine) | M1 – H1 | Gold | in Test |
| **Ibo LTF Entry System** | [`ltf-entry-system/ibo-ltf-entry-system-1.0.pine`](ltf-entry-system/ibo-ltf-entry-system-1.0.pine) | M1, M2, M5 | – | **in Nutzung** |
| **TJR-Style Sessions** – Session-Hoch/-Tief | [`sessions-indikator/tjr-style-sessions-1.2.pine`](sessions-indikator/tjr-style-sessions-1.2.pine) | M1 – H1 | alle | **in Nutzung** |
| **Lux-IBO FVG Entry** – Einstiegsplan an jeder FVG (Basis LuxAlgo) | [`lux-ibo-fvg-entry/`](lux-ibo-fvg-entry/) – noch keine Datei | M5 – M15 | Gold | in Planung |

*in Nutzung* = läuft bei dir auf dem Chart · *in Test* = gebaut und auf Gold geprüft, wird beobachtet · *in Planung* = besprochen und getestet, noch nicht gebaut.

## Aufbau des Repositories

- **Ein Ordner je Indikator** mit kurzer `README.md` (Was ist es, welche Datei, Ergebnisse).
- Im Ordner liegt nur die **aktuelle** Version, alle älteren Versionen im Unterordner `archiv/`.
- Die Details stehen in `versionen.md` (Änderungen je Version) und `tests.md` (Testzahlen).
- Alle offenen Ideen: [`fuer-spaeter.md`](fuer-spaeter.md) (Übersicht) und als Tickets unter [Issues](https://github.com/ibobedel-dot/Trading-Indikatoren/issues).

## Offene Aufgaben (Issues)

| Nr. | Aufgabe | Art |
|---|---|---|
| [#8](https://github.com/ibobedel-dot/Trading-Indikatoren/issues/8) | IFVG-CISD 1.6 gebaut – im Chart prüfen (Linien, Tabelle) | prüfen |
| [#10](https://github.com/ibobedel-dot/Trading-Indikatoren/issues/10) | M5-Long-Signale im Aufwärtstrend prüfen | später prüfen |
| [#11](https://github.com/ibobedel-dot/Trading-Indikatoren/issues/11) | Fairer Vergleich aller Indikatoren (mit Kosten) | Test |
| [#12](https://github.com/ibobedel-dot/Trading-Indikatoren/issues/12) | FVG-Zone: Mitte-Regel per Schlusskurs, Gegen-Trend grau | Test |
| [#13](https://github.com/ibobedel-dot/Trading-Indikatoren/issues/13) | FVG-Zone: H1/H4 als Trendoption auf M5 | Test |
| [#14](https://github.com/ibobedel-dot/Trading-Indikatoren/issues/14) | IFVG-CISD HTF 1.1: H1-Profil mit FVG 0,15 × ATR | Test |

## In TradingView verwenden

1. Auf die `.pine`-Datei klicken und oben rechts das **Kopier-Symbol** („Copy raw file“) drücken.
2. In TradingView den **Pine-Editor** öffnen, den Code einfügen und auf **Zum Chart hinzufügen** klicken.
3. Alarme: Bedingung **„Any alert() function call“** wählen, dann kommen alle eingeschalteten Alarme mit Preisen.

**Hinweis:** Alle Ergebnisse sind vor Kosten und nur auf Gold belastbar. Erst beobachten oder klein traden.
