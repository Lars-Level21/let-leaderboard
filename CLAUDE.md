# CLAUDE.md

Statisches Live-Leaderboard für LET-Golfturniere, veröffentlicht über GitHub Pages (Branch `main`, Ordner `/`). Jeder Push auf `main` geht automatisch live.

## Aufbau

- `index.html` enthält alles: HTML, CSS und JS inline. Kein Build, keine Abhängigkeiten außer Google Fonts.
- `manifest.webmanifest` und `icon-*.png` / `apple-touch-icon.png` für „Zum Home-Bildschirm“.
- UI-Texte auf Deutsch.

## Datenquelle

`https://api.euro.ocs-software.com/let/cache/{series}/{season}/{season}-{tourn}-scores-{params}.json`

- `series`: `qsc` (LET Access / QS) oder `let` (Ladies European Tour)
- Antwort: Turnierdaten auf oberster Ebene (`full_name`, `course_par`, `round`, `live_scoring_mess`, `last_scores_update_time`, `play_suspended` …), Spielerinnen in `scores.scores_entry[]`.
- Wichtige Felder pro Spielerin: `member_no`, `pos` (Gleichstand wird aus doppelten `pos` berechnet, `tied` ist leer), `vspar`, `holes`, `name` (enthält „(NAT)“), `amateur_ind` (`"+"` bei Amateurinnen, sonst leer; „(a)“ im Namen kommt nicht zuverlässig), `nationality`, sowie pro Runde n: `tee_Rn`, `time_Rn`, `vspar_Rn`, `hole_scores_Rn`, `hole_vspars_Rn` (kommagetrennt, 18 Werte).
- CORS ist offen, die Seite ruft die API direkt aus dem Browser auf. Es gibt keine dokumentierte API; Feldnamen wurden aus der Live-Antwort gelesen.

## Regeln

- Bei der Aktualisierung darf die Scroll-Position nicht springen. Das ist der Hauptzweck der Seite.
- Werte aus der API nie als HTML einsetzen ohne `esc()`.
- Markierte Spielerinnen und Einstellungen liegen in `localStorage` (Präfix `letlb.`). Bestehende Schlüssel beibehalten.
