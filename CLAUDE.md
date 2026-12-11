# CLAUDE.md

Statisches Live-Leaderboard für LET-Golfturniere, veröffentlicht über GitHub Pages (Branch `main`, Ordner `/`). Jeder Push auf `main` geht automatisch live.

## Aufbau

- `index.html` enthält alles: HTML, CSS und JS inline. Kein Build, keine Abhängigkeiten außer Google Fonts.
- `manifest.webmanifest` und `icon-*.png` / `apple-touch-icon.png` für „Zum Home-Bildschirm“.
- UI-Texte auf Deutsch.

## Datenquelle

`https://api.euro.ocs-software.com/let/cache/{series}/{season}/{season}-{tourn}-scores-{params}.json`

- `series`: `let` (Ladies European Tour), `las` (LET Access Series) oder `qsc` (Q-School). Scores eines Turniers sind meist unter mehreren Serien abrufbar, aber nicht gleich aktuell (eine Kopie kann stundenlang stehen bleiben). `fetchJson` ruft alle parallel ab und nimmt die mit dem höchsten `last_scores_update_julian`.
- `params`: `latest` liefert immer die aktuelle Runde (ohne Feld `round`, dann gilt `last_round_with_scores`). Report-Parameter wie `P*1SRC01` (nur Runde 1) oder `P*2ESC02` sind auf eine Runde festgelegt; die Seite ersetzt alles mit `P*<Ziffer>` durch `latest` (`normParams`).
- Turnierliste einer Saison: `…/cache/{let|las}/{season}/tmticx?field=Y&fields=tournaments.tournaments_entry` → `tournaments.tournaments_entry[]` mit `code`, `short_name`, `prix_dates`, `start_date`/`end_date` (TT/MM/JJ). Die LET-Liste enthält auch die Q-School-Turniere (Codes mit „Q“). Rund 500 KB (let) bzw. 270 KB (las), daher erst beim Öffnen des Turnier-Dialogs geladen. Die API antwortet auf unbekannte Pfade mit `200` und `{}`.
- Antwort: Turnierdaten auf oberster Ebene (`full_name`, `course_par`, `round`, `live_scoring_mess`, `last_scores_update_time`, `play_suspended` …), Spielerinnen in `scores.scores_entry[]`.
- Wichtige Felder pro Spielerin: `member_no`, `pos` (Gleichstand wird aus doppelten `pos` berechnet, `tied` ist leer), `vspar`, `holes`, `name` (enthält „(NAT)“), `amateur_ind` (`"+"` bei Amateurinnen, sonst leer; „(a)“ im Namen kommt nicht zuverlässig), `nationality`, sowie pro Runde n: `score_Rn`, `status_Rn` (`C` = beendet), `tee_Rn`, `time_Rn`, `vspar_Rn`, `hole_scores_Rn`, `hole_vspars_Rn` (kommagetrennt, 18 Werte).
- Bei abgeschlossenen Turnieren fehlt `holes`; die Seite zählt dann die Lochscores der Runde. Nicht gespielte Runden (verpasster Cut) haben `vspar_Rn` = `Par`, aber leeren Score und leere Lochscores: gespielt ist eine Runde nur mit Score oder Lochscores.
- CORS ist offen, die Seite ruft die API direkt aus dem Browser auf. Es gibt keine dokumentierte API; Feldnamen wurden aus der Live-Antwort gelesen.

## Regeln

- Bei der Aktualisierung darf die Scroll-Position nicht springen. Das ist der Hauptzweck der Seite.
- Werte aus der API nie als HTML einsetzen ohne `esc()`.
- Markierte Spielerinnen und Einstellungen liegen in `localStorage` (Präfix `letlb.`). Bestehende Schlüssel beibehalten.
