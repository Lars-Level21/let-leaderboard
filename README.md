# LET Leaderboard

Ein eigenes Live-Leaderboard für Turniere der Ladies European Tour und der LET Access Series / Qualifying School. Die offizielle Seite springt bei jeder Aktualisierung wieder nach oben. Diese Seite aktualisiert die Daten im Hintergrund, und die Scroll-Position bleibt erhalten.

**Live:** https://lars-level21.github.io/let-leaderboard/

## Funktionen

- Automatische Aktualisierung (30 s / 60 s / 2 min / manuell), ohne die Seite neu aufzubauen
- Spielerinnen per Stern markieren: Sie erscheinen oben im Block „Markiert“ (wird im Browser gespeichert)
- Scorekarte pro Spielerin durch Antippen der Zeile (Birdie im Kreis, Bogey im Quadrat)
- Linie für Cut bzw. Qualifikation, wenn das Turnier „TOP n“ meldet
- Pfeile für Positionsänderungen seit dem letzten Laden, geänderte Zeilen leuchten kurz auf
- Suche nach Name oder Nation
- Auf dem iPhone über „Zum Home-Bildschirm“ als App nutzbar

## Anderes Turnier anzeigen

Unter **Turnier** einen Link von ladieseuropeantour.com einfügen (die Seite liest Turnier-Code, Saison und Report daraus). Alternativ über URL-Parameter:

```
?tourn=QA24&season=2026&params=P*1SRC01&series=qsc
```

| Parameter | Bedeutung |
|---|---|
| `tourn` | Turnier-Code, z. B. `QA24` |
| `season` | Saison, z. B. `2026` |
| `params` | Report-Parameter aus dem LET-Link (`params=…`) |
| `series` | `qsc` = LET Access / QS, `let` = Ladies European Tour (bei Fehler wird automatisch die andere Serie probiert) |
| `ival` | Intervall in Sekunden, `0` = manuell |

## Datenquelle

Öffentliche JSON-API von OCS Sports, die auch die offizielle LET-Seite nutzt:

```
https://api.euro.ocs-software.com/let/cache/{series}/{season}/{season}-{tourn}-scores-{params}.json
```

Die API erlaubt Abrufe von fremden Seiten (CORS). Deshalb braucht die Seite keinen Server und keinen Build: eine einzige statische `index.html`.
