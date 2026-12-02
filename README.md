# Trading – Indikatoren

Eigene TradingView-Indikatoren (Pine Script v6) für Pepperstone-Märkte:
GER40, US500, NAS100, US30, XAUUSD, XAGUSD, SPOTCRUDE.

## Indikatoren

| Indikator | Ordner | Aktuelle Version | Zeitrahmen | Status |
|---|---|---|---|---|
| Ibo IFVG-CISD | [`ifvg-cisd/`](ifvg-cisd/) | 1.4.2 | M2, M5 | **in Nutzung**; 1.5 = Statistik/Strategietester |
| Ibo IFVG-CISD HTF | [`ifvg-cisd-htf/`](ifvg-cisd-htf/) | 1.0 | H1, H2, H4 | **in Test** (Gold) |
| Ibo FVG-Zone | [`fvg-zone/`](fvg-zone/) | 1.0 | Zone H1/H4 (Auto), Einstieg M5–H1 | **in Test** (Gold) |
| Ibo LTF Entry System | [`ltf-entry-system/`](ltf-entry-system/) | 1.0 | M1, M2, M5 | **in Nutzung** |

Jeder Ordner hat eine eigene README mit Beschreibung, Tests und Änderungen. Im Ordner liegt nur die aktuelle Version (bei IFVG-CISD zusätzlich das Statistik-Werkzeug und der Strategietester). Alle älteren Versionen liegen im Unterordner `archiv/`.

**Status:** *in Nutzung* = läuft bei dir auf dem Chart · *in Test* = gebaut und auf Gold geprüft, wird beobachtet. Die Liste „Für später“ steht in [`ifvg-cisd/README.md`](ifvg-cisd/README.md#für-später).

## In TradingView verwenden

Den Inhalt der `.pine`-Datei kopieren, im Pine-Editor einfügen und auf **Zum Chart hinzufügen** klicken.
